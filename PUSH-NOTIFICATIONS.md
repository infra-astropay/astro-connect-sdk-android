# Push Notifications - Android

AstroPay can send push notifications to your users through your app, for example to tell them about a new movement. Your app receives every push, as it does today, and hands it to the SDK. The SDK answers whether the push belongs to AstroPay.

| Who | Does what |
|-----|-----------|
| Your app | Asks for the notification permission, receives the pushes and the taps, gives the SDK the push token, and opens the SDK when it is closed |
| The SDK | Recognizes AstroPay pushes, shows their notification while your app is open, and goes to the right screen when the user taps |
| Your app | Handles every push that is not from AstroPay, exactly as before |

The SDK has no Firebase dependency and never requests the notification permission. The examples below assume that your app already receives pushes with Firebase Cloud Messaging (FCM).

## Requirements

Push notifications are available from version **1.0.19**.

**1. Use `singleTop` in your launcher activity.** Without it, tapping a notification recreates the activity and closes the SDK it is showing.

**2. Declare the notification permission.** Android 13 and higher also need your app to request it at runtime. Without the permission, no notification is shown.

**3. Set the notification icon.** The SDK uses the same icon as FCM. If you do not set one, it uses your app icon.

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

<application>
    <meta-data
        android:name="com.google.firebase.messaging.default_notification_icon"
        android:resource="@drawable/ic_notification" />

    <activity
        android:name=".MainActivity"
        android:exported="true"
        android:launchMode="singleTop">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>

    <service
        android:name=".MyMessagingService"
        android:exported="false">
        <intent-filter>
            <action android:name="com.google.firebase.MESSAGING_EVENT" />
        </intent-filter>
    </service>
</application>
```

If your app already has a `FirebaseMessagingService`, keep it and add the calls below to it.

**4. Contact the AstroPay integrations team before going live.** AstroPay sends the pushes through your Firebase project, so this must be set up together with the team.

## Receiving a Push

Call `AstroConnect.handlePush` for every push. It returns `false` when the push is not from AstroPay, and then your app handles it.

```kotlin
import com.astropay.connect.AstroConnect
import com.google.firebase.messaging.FirebaseMessagingService
import com.google.firebase.messaging.RemoteMessage

class MyMessagingService : FirebaseMessagingService() {

    override fun onMessageReceived(message: RemoteMessage) {
        val isAstroPay = AstroConnect.handlePush(
            data = message.data,
            title = message.notification?.title,
            body = message.notification?.body,
            messageId = message.messageId,
        )
        if (!isAstroPay) {
            // Not from AstroPay: handle your own push here
        }
    }

    override fun onNewToken(token: String) {
        PushTokenHolder.update(token) // See "The Push Token"
    }
}
```

When `handlePush` returns `true`, do not show a notification yourself: the SDK already did, if the push has a title or a body. These notifications use a channel named "AstroPay notifications", which the user can see in the system settings.

Receiving a push never changes the screen. Only a tap does.

> To check the owner of a push without handling it, use `AstroConnect.isAstroPayPush(message.data)`.

## Handling the Tap

A tapped notification starts your launcher activity, or calls its `onNewIntent` if it is already running. Pass the intent to `AstroConnect.handlePushTap` in both places, from the main thread. When the SDK is open and showed the notification itself, it takes the tap directly and your activity receives nothing.

```kotlin
import android.content.Intent
import android.os.Bundle
import androidx.activity.compose.setContent
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import androidx.fragment.app.FragmentActivity
import com.astropay.connect.AstroConnect
import com.astropay.connect.core.AstroConfiguration
import com.astropay.connect.core.AstroPushTapResult
import com.astropay.connect.core.AstroResult
import com.astropay.connect.views.AstroConnectView

class MainActivity : FragmentActivity() {

    // The SDK is on screen while this is not null
    private var sdkConfiguration by mutableStateOf<AstroConfiguration?>(null)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // A restored activity receives its old intent again, which is not a new tap
        if (savedInstanceState == null) {
            handlePushTap(intent)
        }

        setContent {
            val configuration = sdkConfiguration
            if (configuration != null) {
                AstroConnectView(
                    configuration = configuration,
                    onResult = { result ->
                        when (result) {
                            is AstroResult.Closed, is AstroResult.Failure -> sdkConfiguration = null
                            else -> Unit
                        }
                    },
                )
            } else {
                Button(onClick = { openAstroPay() }) {
                    Text("Open AstroPay")
                }
            }
        }
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        setIntent(intent)
        handlePushTap(intent)
    }

    private fun handlePushTap(intent: Intent) {
        when (val result = AstroConnect.handlePushTap(intent)) {
            is AstroPushTapResult.OpenSdk -> openAstroPay(result.deeplink)
            AstroPushTapResult.Handled -> Unit
            AstroPushTapResult.NotAstroPay -> {
                // Not from AstroPay: handle your own intent here
            }
        }
    }

    // Creates a new configuration each time, with the latest token
    private fun openAstroPay(deeplink: String? = null) {
        sdkConfiguration = AstroConfiguration.builder()
            .setEnvironment("sandbox")
            .setAppIssuer("your-app-issuer")
            .setClientId("your-client-id")
            .setPartnerUserId("your-partner-user-id")
            .setAccessToken("your-access-token")
            .setDeeplink(deeplink)
            .setPushToken(PushTokenHolder.latest)
            .build()
    }
}
```

| Result | Meaning | What to do |
|--------|---------|------------|
| `OpenSdk(deeplink)` | The SDK is closed | Open the SDK with this `deeplink` in the configuration. It is `null` when the push has no destination: open the SDK anyway |
| `Handled` | The SDK is open and received the tap, or this tap was already processed | Nothing |
| `NotAstroPay` | The intent has no AstroPay push. A normal launch of your app also returns this | Continue as usual |

> **If your launcher activity only forwards to another activity** (for example, a splash screen), the tap arrives at the launcher. Call `handlePushTap` there, with the launcher's own intent, and pass the result on to the next activity: whether it must open the SDK, and the `deeplink`. If that activity may already be running, start it with `FLAG_ACTIVITY_CLEAR_TOP` and `FLAG_ACTIVITY_SINGLE_TOP`, so that the SDK it is showing stays open.

Keep in mind:

- **Cold start.** When the app is closed, the tap arrives in `onCreate` and the result is `OpenSdk`. If your app must sign the user in or get an access token first, keep the `deeplink` and open the SDK when you are ready. The SDK does not keep it for you.
- **Do not interpret the `deeplink`.** Pass it as you received it. It takes priority over `flow`.
- **One configuration per opening.** Each configuration instance opens its `deeplink` once. Create it when you open the SDK, as above, not on every recomposition. If the SDK must stay open when the activity is recreated, for example on rotation, keep the same instance in a `ViewModel`.

## The Push Token

AstroPay needs the FCM token of your app to send pushes to the user's device. The SDK never asks Firebase for it: your app provides it in two ways, and both are needed.

| When | How |
|------|-----|
| Every time you open or [pre-load](README.md#pre-loading) the SDK | `setPushToken(token)` in the configuration |
| When the token changes | `AstroConnect.updatePushToken(token)`. It reaches an SDK that is open or pre-loaded, and does nothing otherwise |

Keep the latest token in one place and always build the configuration with it:

```kotlin
import com.astropay.connect.AstroConnect
import com.google.firebase.messaging.FirebaseMessaging

object PushTokenHolder {
    @Volatile
    var latest: String? = null
        private set

    // Call it when your app starts, for example in Application.onCreate
    fun loadCurrentToken() {
        FirebaseMessaging.getInstance().token.addOnSuccessListener { token -> update(token) }
    }

    // Call it also from FirebaseMessagingService.onNewToken
    fun update(token: String) {
        latest = token                      // For the next time the SDK opens
        AstroConnect.updatePushToken(token) // For the SDK that is open or pre-loaded now
    }
}
```

- Do not reuse an old configuration object: it brings its old token back.
- A blank token is ignored.
- A different `deeplink` or `pushToken` does not discard a pre-load. The SDK uses the values of the configuration you pass to `AstroConnectView`. If that configuration has no `pushToken`, the pre-loaded SDK keeps the one it has.
- Logging out of AstroPay inside the SDK does not stop the pushes to that device. Your app does not need to call anything.

## What to Expect

A **visible** push has a title or a body. A **silent** push has neither, and only refreshes information in the SDK.

| App state | Visible push | Tap | Silent push |
|-----------|--------------|-----|-------------|
| SDK open | The SDK shows the notification | The open SDK goes to the destination. Your app does nothing | The SDK refreshes |
| App open, SDK closed | The SDK shows the notification | Your app opens the SDK (`OpenSdk`) | No effect |
| App in background | The system shows the notification | Your app comes to the front. `Handled` if the SDK was open, `OpenSdk` if not | The SDK refreshes if it was open |
| App closed | The system shows the notification | Your app starts and opens the SDK (`OpenSdk`) | No effect |

Silent pushes act only while the SDK is open. They are not kept for later.

> Android does not deliver pushes to an app that was force-stopped until the user opens it again. On some devices, swiping the app away from recents has the same effect.

## Testing Your Integration

AstroPay marks its own pushes, so you never add anything to them in production. To simulate one, send a message from your own Firebase project with `origin` set to `AP_PLATFORM` in `data`:

```json
{
  "message": {
    "token": "<fcm-token>",
    "notification": { "title": "AstroPay", "body": "You have a new movement" },
    "data": { "origin": "AP_PLATFORM", "deeplink": "x://activities" }
  }
}
```

Check that:

- [ ] With the SDK open, the notification appears, the screen does not change, and the tap opens the activities.
- [ ] With the app open and the SDK closed, the notification appears, and the tap opens the SDK in the activities.
- [ ] With the app in background, the tap brings the app back and opens the activities, both with the SDK open and closed.
- [ ] With the app closed, the tap starts the app and opens the SDK in the activities.
- [ ] After you close the SDK and rotate the device, or reopen the app from recents, the SDK does not open again by itself.
- [ ] The same message without `origin` reaches your own push handling, both when it arrives and when it is tapped.
- [ ] On Android 13 or higher, your app requests the notification permission.
- [ ] The configuration has a non-null `pushToken` when you open the SDK.
