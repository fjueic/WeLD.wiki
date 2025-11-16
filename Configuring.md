# Widget Configuration

WeLD widgets are configured using **Python files**.

---

## Directory Structure

All widget configurations must be placed under:

```
$XDG_CONFIG_HOME/weld/[widget_name]/
```

Each widget directory should contain:

- `config.py` – **Required**
- `index.html` – **Optional**, only used if no remote `url` is defined in config

**Example:**

```
~/.config/weld/datentime/
├── config.py
└── index.html
```

---

## `config.py` Structure

A widget is configured using a Python dictionary named `config`.

```python
config = {
    "title": "datentime",
    "layer": "bottom",
    "anchors": ["right", "bottom", "top", "left"],
    "focus": "none",
}
```

---

## Available Configuration Keys

| Key                           | Type        | Description                                                                                   |
|-------------------------------|-------------|-----------------------------------------------------------------------------------------------|
| `title`                       | `str`       | Name of the widget.                                                                           |
| `url`                         | `str`       | URL to load widget from. If not provided, `index.html` is used.                               |
| `layer`                       | `str`       | `"top"`, `"bottom"`, `"background"` or `"overlay"` — controls stacking layer.                 |
| `anchors`                     | `list[str]` | Any of `"top"`, `"bottom"`, `"left"`, `"right"` — controls alignment.                         |
| `top`/`bottom`/`left`/`right` | `int`       | Manual offset from screen edge (in pixels). Only used if `anchors` is set.                    |
| `top`                         | `int`       | Offset from the top edge of the screen.                                                       |
| `bottom`                      | `int`       | Offset from the bottom edge of the screen.                                                    |
| `left`                        | `int`       | Offset from the left edge of the screen.                                                      |
| `right`                       | `int`       | Offset from the right edge of the screen.                                                     |
| `reserved_space`              | `int`       | Reserve screen space (e.g., for a bar).                                                       |
| `focus`                       | `str`       | `"none"`, `"on_demand"`, or `"exclusive"` — define focus behavior. Defaults to `"on_demand"`. |
| `syncDimension`               | `bool`      | Sync window size with body of web content.                                                    |
| `inputMask`                   | `bool`      | Enable input masking for interactivity.                                                       |
| `height`                      | `int`       | Initial window height.                                                                        |
| `width`                       | `int`       | Initial window height.                                                                        |
| `transparency`                | `bool`      | Make background transparency.                                                                 |



---

## Notes

- A widget **must** have either an `index.html` or a valid `url`.
- All widget configs live under `$XDG_CONFIG_HOME/weld/`.

---

# State Update System(Backend to Frontend Data Flow)

Widgets in WeLD can receive data from the backend using the `states` mechanism, defined inside each widget's `config.py`.

This system allows the frontend (whatever framework you might be using) to bind to named backend data sources and define how and when data should be fetched or pushed.

---

## Example: `config.py`

```python
states = [
    {
        "event": "getApps",
        "updateStrategy": "manual",
        "script": "python weld/utils/get_apps.py",
        # "handler": lambda data, setState: setState(data),
    },
    {
        "event": "setA",
        "updateStrategy": "ipc",
        "interval": 1000,
        "script": "path the hyprland socket",
        "handler": handleA,
    },
]
```

---

## Config Options

| Key              | Type       | Description                                                                                                                      |
|------------------|------------|----------------------------------------------------------------------------------------------------------------------------------|
| `event`          | `str`      | Name of the event frontend can listen to `weld:{event}`                                                                   |
| `updateStrategy` | `str`      | Strategy to fetch or receive data (see below).                                                                                   |
| `interval`       | `int`      | Used only with `"interval"` strategy (in ms).                                                                                    |
| `script`         | `str`      | Command to execute or socket to listen to. Can include `{arg}` placeholders.                                                     |
| `handler`        | `function` | Optional Python function: `(data: str, setState: Callable[[str], None]) -> None` to process data before sending to the frontend. |
|                  |            |                                                                                                                                  |

---

## Update Strategies

| Strategy    | Description                                                                                     |
|-------------|-------------------------------------------------------------------------------------------------|
| `interval`  | Runs the `script` every `interval` ms. Can also be triggered manually.                          |
| `once`      | Runs the `script` once on load. Can be triggered again manually.                                |
| `continous` | Runs a long-lived process. Each new line is sent to the frontend.                               |
| `ipc`       | Listens to a socket. Data is sent to the frontend as it arrives. Like continuous, but uses IPC. |
| `manual`    | No automatic updates. Frontend must trigger the `script` explicitly.                            |
| `service`   | Uses a persistent service(entire section below) to push updates. See WeLDService documentation.                |

---

## Frontend Integration

- The frontend can listen for events using the `weld:{event}` format.
- The data will be received as a custom event with the data in `event.detail`.
- If data is valid JSON, it will be parsed automatically.
- If a `handler` is defined in Python, it's called like:

```python
handler(data: str, setState: Callable[[str], None])
```

- `setState("...")` sends the data to the frontend.

---

## Notes

- `script` can contain placeholders like `{arg1}`, `{arg2}` to be dynamically filled by the frontend when triggering.
- The Python backend does **not** store state — it only pushes updates or executes scripts.
- This mechanism allows the frontend to reactively manage state by binding to backend data streams. It acts more like a **data pipeline** than a traditional state management store.
---

# Frontend to Backend Data Flow

WeLD uses a message-passing system to communicate from the widget frontend (JavaScript) to the backend (Python). This enables the frontend to request actions such as widget focus control.
Widgets can use this to configure layout, focus, and more — directly from JavaScript.

---

## `window.weld()` API (Frontend)

The frontend can send messages using the global `window.weld()` function:

## Usage

```js
window.weld({
  type: "configureGTKLayerShell",
  config_layer: {
    layer: "overlay",
    anchors: ["left", "right"],
    top: 10,
    reserved_space: 40
  }
});
```

- This sends a structured message to the backend.

---

## Supported Message Types
These are the currently supported message types you can send from the frontend to the WeLD backend using `window.weld()`:

| Type                     | Description                                                                                                                                                             |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `configureGTKLayerShell` | Configure window position, layer, anchors, offsets, and reserved space.                                                                                                 |
| `configureFocus`         | Set widget focus mode (`none`, `on_demand`, `exclusive`).                                                                                                               |
| `syncDimension`          | Send size for syncing (width & height). Though it is for the configuration option `syncDimension` in `config.py`, it can be used to update the widget size dynamically. |
| `manual_state_update`    | Send key-value pairs to backend for syncing arbitrary widget state.                                                                                                     |
| `exec`                   | Run a bash cmd. Yes, unsafe, will see how to handle this later.                                                                                                         |
| `close`                  | Close the current widget window.                                                                                                                                        |
|                          |                                                                                                                                                                         |

### `configureGTKLayerShell`

Change layout-related properties like layer, position, and reserved space.

```js
window.weld({
  type: "configureGTKLayerShell",
  config_layer: {
    layer: "bottom",
    anchors: ["top", "left", "right"],
    top: 5,
    reserved_space: 30
  }
});
```

**Available options:**
- `layer`: Same as `config.py` (`"top"`, `"bottom"`, `"background"`, `"overlay"`)
- `anchors`: List of anchors to use for positioning (e.g., `["top", "left"]`)
- `top`, `bottom`, `left`, `right`: Offsets from screen edges (in pixels)
  - `top`: Offset from the top edge
  - `bottom`: Offset from the bottom edge
  - `left`: Offset from the left edge
  - `right`: Offset from the right edge
- `reserved_space`: Space to reserve

---

### `configureFocus`

Change how the widget handles focus.

```js
window.weld({
  type: "configureFocus",
  focus: "on_demand" // "none" | "on_demand" | "exclusive"
});
```

---

### `syncDimension`

Send widget dimensions (used for auto-sizing).

```js
window.weld({
  type: "syncDimension",
  width: 800,
  height: 60
});
```

---

### `manual_state_update`

Send trigger to update backend state manually. `event` must be defined in `config.py` under `states`.

```js
window.weld({
    type: "manual_state_update",
    event: "getApps",
});
```

---

### `close`

Closes the widget window.

```js
window.weld({
  type: "close"
});
```

---

## Key Bindings Configuration for WeLD

The `binds` list defines global key bindings for the WeLD system:

```python
binds: list[dict] = [
    {
        "event": "toggle",              # Event name for listening
        "bind_event": ("SUPER", "R")       # Hyprland-style keyboard binding (MOD + KEY)
    }
]
```


Add the following line to your hyprland.conf:
```
source = ./weld.conf
```

## Service

This provides a pattern for running persistent Python logic inside WeLD.

The `WeLDService` class is an Abstract Base Class (ABC) designed to be
the foundation for creating persistent background services within the
WeLD widget framework.\
Its primary purpose is to provide a standardized way to run continuous
Python logic (e.g., polling an API, monitoring system files, running a
timer) and communicate with the widget's frontend (JavaScript).

To use it, you must subclass `WeLDService` and implement the abstract
`start` method.\
`WeLDService` can be imported using:

``` python
from weld.services import WeLDService
```

## Core Concepts

### 1. Service Lifecycle

The `WidgetWindow` container manages the lifecycle of your service:

-   **Initialization:**\
    It creates an instance of your service subclass, passing the
    `setState` function to its `__init__` constructor.

-   **Start:**\
    It calls your `start()` method one time.

-   **Shutdown:**\
    When the widget is closed, it calls the `stop_function` that you
    returned from `start()`.

### 2. State Updates (Python → JS)

The `self._setState` function is your primary way to send data to the
frontend.

-   It is **thread-safe**, meaning you can call it from any background
    thread.
-   It accepts a **single string argument**, typically JSON formatted.

Example:

``` python
self._setState('{"cpu_usage": 15.4, "status": "active"}')
```

### 3. Event Handling (JS → Python)

The `handlers_dict` you return from `start` allows the frontend to call
your Python methods.

-   It's a dictionary mapping **string names** (defined by you) to
    **Python callables**.
-   When the frontend calls an event `manual_state_update`
    WeLD looks up executes the corresponding function.

### 4. Non-Blocking Execution

Your `start()` method **must not block** the main thread.

It should perform setup (such as starting a thread or scheduling a
timer) and then return immediately.

Implementation wrapper for [Astal Library](https://github.com/aylur/astal) can be found in `weld/services/`.

