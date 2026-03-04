# ◽ MouseRemotePro — Mobile Client 
---
A native Android application built with .NET MAUI. It operates as an advanced wireless peripheral for Windows PCs, offering low-latency input, deep system management, and comprehensive customization.

## ◽ Core Architecture & Flow

```mermaid
graph TD
  A[Mobile Client Starts] -->|UDP Broadcast :8765| B(Network Discovery)
  B --> C{Server Detected?}
  C -- Yes --> D[Authenticate via PIN]
  C -- No --> E[Manual IP Configuration]
  D --> F[Establish TCP/WebSocket]
  E --> F
  F -->|JSON Payloads| G[Windows API Execution]
```

## ◽ System Features

### ▪️ Trackpad & Gestures
* **Zero-Latency Input:** WebSocket-driven cursor tracking for instantaneous response.
* **Advanced Scrolling:** Two-finger scroll with adjustable sensitivity and an optional Natural Scrolling (inverted) mode.
* **Hardware Customization:** Left-handed button swapping and highly configurable tracking velocity.
* **Custom Backgrounds:** Support for custom gallery images as the trackpad canvas.

### ▪️ Audio & Taskbar Management
* **Volume Mixer:** Individual application audio level adjustments, operating independently of the master volume.
* **Taskbar Switcher:** Real-time synchronization of open Windows applications for seamless remote multitasking.
* **Media Controls:** Master mute, play/pause, and track navigation.

### ▪️ Web Browser Control
* **Tab Management:** Open, close, and switch between active browser tabs remotely.
* **Navigation:** Forward, backward, refresh, and precise zoom scaling controls.

### ▪️ Keyboard & Macros
* **Native Input:** Route Android keyboard text directly to the PC interface.
* **System & Modifier Keys:** Full support for `Ctrl`, `Alt`, `Shift`, `Windows Key`, `Esc`, `Delete`, `Enter`, `Backspace`, and directional arrows.
* **Function Row:** Complete `F1` to `F12` key execution.
* **Shortcuts:** One-tap execution for complex system macros (e.g., `Alt+F4`).

### ▪️ Power Management
* **Session Controls:** Trigger PC Sleep, Lock, Restart, or Shutdown remotely.
* **Mobile Display:** Wake Lock functionality to prevent screen timeout during active control sessions.

## ◽ UI Configuration & Theming
The interface adapts to your workflow, supporting Dark Mode, Light Mode, and System Default themes. The bottom navigation panels can be dynamically reordered via drag-and-drop. 

<details>
<summary><b>Click to expand the 64-color accent palette that can be choosen as app theme</b></summary>
<br>
<img width="891" height="490" alt="image" src="https://github.com/user-attachments/assets/79c3b421-385e-4366-b000-fb863f54a226" />

</details>

---
> [!NOTE]
> A running instance of the Windows Server is strictly required for this application to function.
> ▫️ **[Download the Windows Server (.exe)](https://github.com/Dominik2256/mouse-remote-server)** ▫️
