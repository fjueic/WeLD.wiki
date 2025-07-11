## Bar Example:
In `~/.config/weld/bar/config.py`, you can define the configuration for a bar widget. Here's an example configuration:
```python
config = {
    "title": "bar",
    "layer": "top", 
    "anchors": [
        "left",
        "top",
        "right",
    ],
    "reserved_space": 20,
    "height": 20,
}
```

And then in `~/.config/weld/bar/index.html`, you can define the HTML structure of the bar:
```html
<html>
  <head>
    <title>Bar</title>
  </head>
  <style>
    body {
      padding: 0;
      margin: 0;
      display: flex;
      justify-content: center;
    }
  </style>
  <body>
    Bar Example
  </body>
</html>
```

Make the bar on bottom of the screen by changing the `anchors` in the configuration:
```python
config = {
    "title": "bar",
    "layer": "top", 
    "anchors": [
        "left",
        "bottom",
        "right",
    ],
    "reserved_space": 20,
    "height": 20,
}
```
---
## Reciving data from a script:
```python
config = {
    "title": "bar",
    "layer": "top",
    "anchors": [
        "left",
        "top",
        "right",
    ],
    "reserved_space": 20,
    "height": 20,
}

states = [
    {
        "event": "receiveClipboard",
        "updateStrategy": "continuous",
        "script": "wl-paste -w ~/.config/hypr/script/cliphist.py",
    }
]
```
And you can receive the data in your HTML file:
```html
<html>
  <head>
    <title>Bar</title>
  </head>
  <style>
    body {
      padding: 0;
      margin: 0;
      display: flex;
      justify-content: center;
    }
  </style>
  <body>
    <div id="clipboard"></div>
    <script>
      window.addEventListener("weld:receiveClipboard", (e) => {
        document.getElementById("clipboard").innerText = e.detail;
      });
    </script>
  </body>
</html>
```

---
## Setting up a keybind:
Firstly, `socat` package is required.
To set up a keybind for your widget, you need `source = ./weld.conf` in your hyprland config.
```python
config = {
    "title": "bar",
    "layer": "top",
    "anchors": [
        "left",
        "top",
        "right",
    ],
    "reserved_space": 20,
    "height": 20,
}

binds = [
    {
        "event": "bind",
        "bind_event": ("SUPER", "Q"),
    }
]
```
And for receiving the keybind in your frontend, you can use:
```html
<html>
  <head>
    <title>Bar</title>
  </head>
  <style>
    body {
      padding: 0;
      margin: 0;
      display: flex;
      justify-content: center;
    }
  </style>
  <body>
    <div id="time"></div>
    <script>
      window.addEventListener("weld:bind", (e) => {
          document.getElementById("time").innerText = "Recieved at: " + new Date().toLocaleTimeString();
      });
    </script>
  </body>
</html>
```

