# Getting Started

Welcome to **NotificationEngine** for Godot 4.x!
This page will guide you through your installation, setup, and your first notification.

---

## 📦 Installation
1. Copy the `addons/NotificationEngine/` folder into your Godot project.
2. Enable the plugin:
   - Open the Godot editor.
   - Go to **Project → Project Settings → Plugins**.
   - Enable **NotificationEngine**.
3. Once enabled, godot will add as an autoload `NotificationEngine` which is the heart of this addon.

---

## ⚙️ Setup
This addon is made with simplicity and flexibility in mind so there is little to no setup to be done BUT here is what will happen:
- Upon app loading the engine automatically creates a `CanvasLayer` called `NotificationsRoot`, in which all notifications are spawned.
- Notifications survive scene changes thanks to this, so you don’t need to manually handle them.
- The default alignment is **bottom-right** but there is also **bottom-left** and much more coming in the next updates.

---

## 🚀 Your First Notification

```gdscript
# Example: show a basic notification
NotificationEngine.notify({
    "title": "Hello World!",
    "body": "This is your first notification 🚀"
})
```

When you run the app, a notification will slide in with the title and body text.

---

## 🛠 Customization Basics
Notifications are controlled through **payloads** (which can be Dictionaries or `Payload` resources).

What fields you can use:
- `"title"`: Text shown in the header (Supports BBCode!).
- `"body"`: Text shown in the body section (Supports BBCode!).
- `"icon"`: A `Texture2D` that appears on the left side of `"body"` (optional).
- `"actions"`: Buttons that appear under the body section (array of dictionaries with `id`, `label`, optional `icon`, optional `dismiss`).
- `"theme"`: The theme used for the notification. Can be a String (as of now the only string supported is `"default"`), a custom `Theme` resource or null.
- `"sounds"`: Dictionary with `"in"`, `"out"`, `"action"`, `"close"` as keys for `AudioStream`s.
- `"duration"`: Notification lifetime in seconds (if omitted, the default is 3.0).  
  - `<= 0` → when the duration is set to a value equal or smaller than 0 it becomes `sticky` (stays until manually dismissed).
- `"animation_duration"`: Animation time in seconds (default: 0.3).  
  - `<= 0` → when the animation duration is set to a value equal or smaller than 0 it becomes `instant` (appears/disappears without animation).

### Why Dictionaries AND Payload resources?
Honestly i wasn't sure if this was a good idea or not but considering the complexity of this addon for a newcomer i though it would be a good idea to have a resource that packs every field and option available.

Plus having a custom Resource class allows you to use handy functions such as .to_dict() (on base payload) that return a Dictionary structured EXACTLY how a dict payload should be, allowing for maximum flexibility.

Furthermore you can use Paylods to set default Payloads, hence it's handy (once the default payload is set up) to overwrite ONLY some modules and since the Payload class is a FULL snapshot of the payload it's basically required to have both.

---

## 🎮 Demo Scene
The repository includes a **Demo Scene** to help you experiment:
- Enter title, body, icon, actions, theme, sounds, etc.
- Press **Submit** to spawn a new notification loaded with what you set up in the scene
---

## ✅Next Steps:
- [Payload Instructions](./Payload-Instructions)
