# Signals & Lifecycle

Notifications in **NotificationEngine** follow a simple lifecycle:  
**popup → idle → dismiss (auto, action, or close)**.  
You can react to these stages using signals.

---

## 🔧 Signals

### `notif_popup(notification : Control)`
- Emitted when a notification **enters** (popup animation completes).  
- Use this to react when a notification becomes visible.

---

### `notif_popout(notification : Control)`
- Emitted when a notification **exits** (after out animation).  
- Triggered on:
  - Timeout (`duration > 0`)
  - Manual dismissal (X button)
  - Dismissible action (`dismiss: true`)

---

### `notification_action(notification : Control, notif_id : int, action_id : String)`
- Emitted when a user presses an **action button**.  
- Includes:
  - `notification`: the notification node
  - `notif_id`: unique ID (instance ID of the notification)
  - `action_id`: the ID string defined in the payload

---

## 🔄 Lifecycle Overview

1. **Popup**  
   - Notification is instantiated.  
   - Enters with animation (unless `animation_duration <= 0`).  
   - `notif_popup` signal is emitted.  

2. **Idle**  
   - Notification stays visible.  
   - If `duration > 0`, a timer runs.  
   - If `duration <= 0`, it stays until user interaction (sticky).  

3. **Dismiss**  
   - Triggered by:
     - **Timeout** (auto removal after `duration`).  
     - **Close** (X button → plays `"close"` sound).  
     - **Action** with `"dismiss": true` (button click).  
   - Runs the out animation (unless `animation_duration <= 0`).  
   - `notif_popout` signal is emitted.  
   - Node is freed, stack reflows.

---

## 📖 Example Usage

```gdscript
# Connect to signals in your main scene
...
NotificationEngine.connect("notification_action",_on_notification_action)
...


func _on_notification_action(notification_node : Control, notif_id : int, action_id : String) -> void:
	print("Notification: ",notification_node," Notification ID: ",notif_id," Action ID: ",action_id)
	if notification_node is some_node: # (or also: notif_id == some_id)
		match action_id:
			"case_1":
				# do something
	
			"case_1":
				# do something else

```

---

## ✅ Best Practices
- Always connect to `notification_action` if your game/app logic depends on user choices.  
- Use `notif_popup` to trigger side-effects (e.g., play an extra sound or log).  
- Use `notif_popout` for cleanup (e.g., mark a task as read after dismissal).  
- Remember: signals are re-emitted globally, so you only need to connect once.

---

## 🔗 Related Pages
- [Payload Instructions](./Payload-Instructions)  
- [Actions](./Actions)  
- [Sounds](./Sounds)  
- [NotificationEngine API](./NotificationEngine)
