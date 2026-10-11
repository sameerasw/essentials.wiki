# 🏝️ Island Providers

> Let other apps show their content on the Essentials island, with your approval.

The island can host content from other apps. **Overcast** uses this for weather: its forecast, alerts and effects appear on the island without Essentials containing any weather code. Any app can do the same by implementing a small provider service.

---

## For users

### Connect an app

1. Install the app (for example [Overcast](https://github.com/sameerasw/Overcast/releases/latest)).
2. Open **Island** settings and find **Island apps**.
3. Turn the app on and review the sheet: the app, what it can do and its signing key.
4. Tap **Allow**.

The app now shows on the island, and it is added to the ordered priority list automatically so you can drag it where you want it. The gear opens the app's own island options.

### What an island app can do

- Show icons and short text in the compact pill and the line.
- Draw its own expanded view and Brief card.
- Open itself when you tap or long press.
- Peek or expand the island, rarely: at most one peek per 10 seconds and one expand per 30 seconds.

An island app **cannot** read anything from Essentials. Essentials only shares layout and theme values such as the accent color and the island size.

### Privacy and control

- Installing an app is not enough. Nothing is shown until you approve it.
- Both apps remember each other's signing key. If either key changes, the connection stops and you have to approve again.
- Turn the app off in **Island apps** or in the priority list to disconnect and revoke it. Overcast also lists approved hosts in its own settings, with a switch to revoke.
- Content from an app is size limited and sanitised before it is drawn.

---

## For developers

An island provider is a bound service that publishes JSON and icon bitmaps to Essentials, and optionally renders Compose into a surface Essentials embeds. The island draws the compact pill and the line itself, so every provider looks consistent.

### Quick start

Add the SDK modules from the Essentials repository:

```kotlin
// settings.gradle.kts
include(":island-sdk")
project(":island-sdk").projectDir = file("../essentials/island-sdk")
include(":island-sdk-compose")
project(":island-sdk-compose").projectDir = file("../essentials/island-sdk-compose")

// app/build.gradle.kts
implementation(project(":island-sdk-compose"))
```

Declare the service:

```xml
<service android:name=".MyIslandService" android:exported="true">
    <intent-filter>
        <action android:name="com.sameerasw.island.PROVIDER" />
    </intent-filter>
    <meta-data android:name="com.sameerasw.island.provider.label" android:value="@string/island_label" />
    <meta-data android:name="com.sameerasw.island.provider.description" android:value="@string/island_description" />
    <meta-data android:name="com.sameerasw.island.provider.priority" android:value="58" />
</service>
```

Publish data when the host connects, and again whenever it changes:

```kotlin
class MyIslandService : ComposeIslandProviderService() {

    override fun onAttached(host: IslandHostHandle, info: HostInfo) {
        host.publish(
            IslandPayload(
                items = listOf(
                    IslandItemPayload(
                        key = "demo",
                        compact = listOf(
                            IslandCellPayload("demo.icon", iconId = "icon"),
                            IslandCellPayload("demo.value", text = "42", tone = IslandTone.NONE),
                        ),
                        line = IslandLinePayload("Demo", "Something happened", iconId = "icon"),
                        expanded = IslandExpandedPayload(heightDp = 240),
                    ),
                ),
            ),
            assets = mapOf("icon" to iconBitmap()),
        )
    }

    override fun hasExpandedContent(itemKey: String) = itemKey == "demo"

    @Composable
    override fun ExpandedContent(itemKey: String) { /* your Compose UI */ }
}
```

### What you can send

| Piece | Where it appears |
|---|---|
| `compact` cells (1 or 2) | The pill around the camera |
| `line` | The peek row |
| `expanded` | Your own Compose view, embedded by the host (Android 11+) |
| `briefCards` | Cards in the Brief overview, with an optional page |
| `interactions` | Tap, long press and expanded tap actions: open app, callback, expand an item, collapse |
| `priority`, `priorityOverride` | Default order and temporary urgency |

Tones are `accent`, `alert` and `none` (use `none` for multi color icons). Icons are bitmaps keyed by `iconId`, 96 px is plenty.

### Limits

| Item | Limit |
|---|---|
| Items / Brief cards | 6 / 4 |
| Keys | 64 characters |
| Cell text / line text | 32 / 120 characters |
| Expanded height | 80 to 640 dp |
| Icons | 256 px each, 48 total, 4 MB total |
| Updates | About one every 150 ms is applied |
| Peek / expand | One per 10 s (up to 8 s) / one per 30 s |

### Drawing the expanded view

The host embeds a surface from your process, so:

1. Leave the top `HostInfo.cameraClearancePx` free for the camera row.
2. Draw your own black background and clip it to `HostInfo.cornerPx`, otherwise the wallpaper shows through.
3. Use the natural height and report it with `host.resize(itemKey, px)`.
4. Add `Modifier.islandSnapshot { host.snapshot(itemKey, it) }` so the host can show a picture while the island animates.
5. Honor `HostInfo.powerSave` by turning heavy effects off.

### Approval flow

Essentials owns all approval UI. On Allow it binds your service and calls `grantHost()`. Your service accepts only the Essentials package, stores the grant pinned to Essentials' signing certificate and answers. Every later call is checked against that grant. Override `onHostGrantRequested` to refuse, and use `HostGrantStore.revoke` from your own settings to revoke.

### Full reference

The complete contract, security model, lifecycle notes and a skeleton for the expanded view are in the repository:

- [ISLAND_PROVIDERS.md](https://github.com/sameerasw/essentials/blob/main/docs/ISLAND_PROVIDERS.md)
- [ISLAND.md](https://github.com/sameerasw/essentials/blob/main/docs/ISLAND.md)
- Reference provider: [Overcast](https://github.com/sameerasw/Overcast), `weather/island/`
