# Actions

Actions are interactive buttons you can add to a notification.  
They allow the user to respond (e.g., confirm, cancel, retry) directly from the popup.

---

## 🔧 Structure
Actions are defined as an **Array of Dictionaries** inside the payload:

Each action dictionary supports:
- `"id"` (String, **required**) → Unique identifier for the action.  
- `"label"` (String, **required**) → The button text.  
- `"icon"` (Texture2D, optional) → An icon for the button.  
- `"dismiss"` (bool, optional) → If `true`, the notification is dismissed after pressing. Default = `false`.

---

## 📖 Example
<insert triple backtick here>gdscript
NotificationEngine.notify({
    "title": "Incoming Friend Request",
    "body": "Alice wants to add you.",
    "actions": [
        { "id": "accept", "label": "Accept", "dismiss": true },
        { "id": "reject", "label": "Reject", "dismiss": true },
        { "id": "later", "label": "Later", "dismiss": false }
    ]
})
<insert triple backtick here>

This payload creates a notification with 3 buttons.  
- **Accept/Reject** close the notification automatically.  
- **Later** keeps the notification open until the user dismisses it manually or its duration expires.

---

## 🎨 Behavior & Styling
- If both `label` and `icon` are present, the icon is shown to the left of the text.  
- If only `icon` is present, it is centered.  
- If only `label` is present, it behaves like a standard button.  
- Buttons are arranged in a **horizontal flow container** inside the notification body and expand by default (to get what i mean instance three buttons with long labels, in theory the third since it exceeds the notification lenght, will flow into the next line and expand to take up the whole space).

---

## 📡 Signals
When a button is pressed:
- The button emits a signal
- Which gets detected by the notification which in turn emits `action_triggered`.  
- Finally he engine detects this and re-emits it globally as `notification_action(notification, notif_id, action_id)`.

You can connect to `NotificationEngine.notification_action` to handle actions anywhere in your project.

---

## ✅ Best Practices
- Always provide unique `"id"` values for each action (to avoid duplicates or just to prevent confusion).  
- Use `"dismiss": true` for confirm/cancel style actions.  
- Use `"dismiss": false` (or omit it if you prefer) when you need user input before dismissal (e.g., multi-step forms).  
- Keep labels CLEAR to prevent misinterpretation by the user.

---

## 🔗 Related Pages
- [Payload Instructions](./Payload-Instructions)  
- [Sounds](./Sounds)  
- [Signals & Lifecycle](./Signals-and-Lifecycle)
