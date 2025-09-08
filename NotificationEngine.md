# NotificationEngine

This page documents the **NotificationEngine singleton**:  
how to use its API, what you can configure, and how it works in general.

---

## 🔧 Overview
- **NotificationEngine** is autoloaded as a singleton when you enable the plugin.  
- It is responsible for:
  - Creating and managing notifications.
  - Handling stacking and reflow.
  - Applying default payloads and configuration.
  - Emitting global signals for notification lifecycle.

You can call its methods from anywhere in your project, as long as NotificationEngine is running (AFTER autoloads have loaded).

---

## 📢 Main API

### `notify(payload : Variant) -> void`
Creates and shows a new notification.

- `payload` can be either:
  - A **Dictionary** with fields (`title`, `body`, `icon`, `actions`, `theme`, `duration`, `animation_duration`, `sounds`).
  - A **Payload Resource** (`.tres` file or `Payload.new()`).
- The engine automatically merges this payload with the default payload (if set).
- Example:

```gdscript
NotificationEngine.notify({
    "title": "New Message",
    "body": "You have 3 unread messages.",
    "duration": 5.0
})
```

---

### `set_default_payload(payload : Variant) -> void`
Sets a **default payload** saved to disk (`user://NotificationEngine/DEFAULT_PAYLOAD.tres`).  
This payload is applied before any custom payload, providing reusable defaults.

- Accepts a **Dictionary** or a **Payload Resource**.
- Useful for setting default theme, sounds, or durations.
- Example:

```gdscript
var default_payload := {
    "theme": "default",
    "duration": 4.0
}
NotificationEngine.set_default_payload(default_payload)
```

---

### `clear_default_payload() -> void`
Removes the default payload from memory and disk.  
Subsequent notifications won’t apply it.

---

### `set_spacing(new_spacing : float) -> void`
Sets the vertical spacing between notifications.  
Automatically reflows existing notifications.

---

### `set_alignment(mode : SIDE) -> void`
Sets the alignment for new notifications.  
Options are:
- `NotificationEngine.SIDE.BOTTOM_RIGHT`
- `NotificationEngine.SIDE.BOTTOM_LEFT`

Existing notifications keep their alignment; only new ones use the updated mode.

---

### `get_alignment() -> SIDE`
Returns the current alignment mode.

---

## 📡 Signals
NotificationEngine emits signals you can connect to globally:

- `notif_popup(notification : Control)`  
  Emitted when a notification is shown.

- `notif_popout(notification : Control)`  
  Emitted when a notification is dismissed/closed.

- `notification_action(notification : Control, notif_id : int, action_id : String)`  
  Emitted when an action button is pressed.

---

## ⚙️ Configuration Notes
- Notifications are spawned inside a `CanvasLayer` called **NotificationsRoot**.
- Reflow happens automatically when:
  - A new notification is added.
  - A notification is dismissed.
  - The window is resized.
- The engine warns if the total stack height exceeds the viewport.
- Default payload and global sounds are persistent until explicitly cleared.

---

## ✅ Best Practices
- Use **Dictionary payloads** for quick, dynamic notifications.
- Use **Payload Resources** for reusable styles / defaults or for complete snapshots of the notification.
- Keep **sounds** short to prevent cutoff (≤ `animation_duration` for out/close).
- Prefer sticky notifications (`duration <= 0`) only for important, user-driven events.

---

## 🔗 Related Pages
- [Getting Started](./Getting-Started)  
- [Payload Instructions](./Payload-Instructions)  
- [Actions](./Actions)  
- [Sounds](./Sounds)
