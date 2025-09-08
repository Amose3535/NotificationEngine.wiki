# Sounds

Notifications can play **short audio cues** when they appear, disappear, or when the user interacts with them.  
Sounds are optional and defined in the payload.

---

## 🔧 Structure
Sounds are provided as a **Dictionary** with the following keys:

- `"in"` → Played when the notification enters (popup).  
- `"out"` → Played when the notification exits automatically.  
- `"action"` → Played when an action button is pressed.  
- `"close"` → Played when the notification is dismissed manually (e.g., X button).  

Each value must be an `AudioStream` resource.  
If a key is `null`, it clears the sound for that event.  
If a key is missing, the engine falls back to the global default (if defined).

---

## 📖 Example
<insert triple backtick here>gdscript
var sound := preload("res://ding.ogg")

NotificationEngine.notify({
    "title": "New Message",
    "body": "You received a private message.",
    "sounds": {
        "in": sound,
        "action": sound,
        "close": sound
    }
})
<insert triple backtick here>

- Plays a sound on popup, on action, and when dismissed with the close button.  
- No sound will play on automatic timeout (`out`) because it is not defined.

---

## 🎨 Behavior
- Sounds are played through dedicated `AudioStreamPlayer`s created inside each notification.  
- Each key is independent (you can set only `"in"` or only `"close"`, etc.).  
- Global sounds can be configured in the engine through a default payload and are used when the payload does not define them or doesn't overwrite them.  
- If both `"out"` and `"close"` are defined and the user presses the X button, **both** are played so if you don't want double sound or sound overlapping it is suggested to pick one and assign the sound to THAT (however results may vary depending on what you choose).

---

## ⚠️ Limitations
- Sounds must be short UI cues (clicks, beeps, swooshes).  
- For best results:
  - `"in"` can last up to `duration + animation_duration` (but may be cut if the notification is dismissed early).  
  - `"out"` and `"close"` should be ≤ `animation_duration`.  
  - Sounds in general should be kept short to prevent confusion.  
- Longer audio will be **cut off** when the notification is freed.

---

## ✅ Best Practices
- Use distinctive sounds for different actions (e.g., error vs success).  
- Keep sounds short and subtle to avoid overwhelming the user.  
- Define global defaults if you want consistent sounds across your project.  
- Use `"dismiss": true` on actions if you want the `"action"` sound + dismissal sound together.

---

## 🔗 Related Pages
- [Payload Instructions](./Payload-Instructions)  
- [Actions](./Actions)  
- [Signals & Lifecycle](./Signals-and-Lifecycle)
