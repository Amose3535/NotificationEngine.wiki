# Payload Instructions

Notifications in **NotificationEngine** are built from **payloads**.  
A payload describes the content and behavior of a notification (title, body, icon, actions, sounds, etc.).

You can provide a payload in **two ways**:
- A **Dictionary** (`Dictionary` payload)
- A **Resource** (`Payload` class, `.tres` file)

---

## 📖 Dictionary Payload
A dictionary is the fastest way to create a notification.  
Pass it directly to `NotificationEngine.notify()`:

```gdscript
NotificationEngine.notify({
    "title": "Dictionary payload",
    "body": "This was created from a simple dictionary.",
    "duration": 4.0
})
```

**Pros:**
- Quick and lightweight.
- Perfect for one-off notifications or dynamic content.

**Cons:**
- Harder to reuse across different parts of your project.
- Less type safety (mistyped keys will be ignored).

---

## 📦 Payload Resource
A `Payload` is a **Godot Resource** (class `Payload`) that can be created and saved as `.tres`.

```gdscript
# Create a reusable Payload resource
var payload := Payload.new({
    "title": "Resource Payload",
    "body": "This can be saved and reused.",
    "theme": "default"
})

NotificationEngine.notify(payload)
```

You can also save a payload as `.tres` in the editor and load it later:

```gdscript
var reusable := preload("res://my_payload.tres")
NotificationEngine.notify(reusable)
```

**Pros:**
- Reusable across scenes and projects.
- Type-safe (fields are defined as Resource properties).
- Can be edited directly in the Godot Inspector.

**Cons:**
- Slightly more setup compared to dictionaries.

---

## 🧭 When to Use Which
- **Dictionary payloads**:  
  - Quick tests.  
  - Dynamic content (e.g., notifications built from runtime data).  
- **Payload resources**:  
  - Default or repeated notification styles.  
  - Notifications that need to be edited by non-programmers (designers, content creators).  
  - Cleaner, more maintainable projects.

---

## 🔧 Complex Notifications
You can mix and match most fields in payloads:

```gdscript
var icon := preload("res://icon.svg")
var sound := preload("res://ding.ogg")

NotificationEngine.notify({
    "title": "Complex notification",
    "body": "Includes actions, theme, and sounds.",
    "icon": icon,
    "theme": "default",
    "duration": 0,   # Sticky (must be dismissed manually)
    "actions": [
        { "id": "accept", "label": "Accept", "dismiss": true },
        { "id": "reject", "label": "Reject", "dismiss": true },
        { "id": "later", "label": "Remind me later", "dismiss": false }
    ],
    "sounds": {
        "in": sound,
        "action": sound,
        "close": sound
    }
})
```

This payload shows:
- A sticky notification (duration ≤ 0).
- Multiple actions with different dismiss behaviors.
- Custom sounds for enter, action, and close events.

---

## ✅ Next Steps
- [Actions](./Actions).
- [Sounds](./Sounds).
- [NotificationEngine](./NotificationEngine).
