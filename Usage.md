## Install

Dependencies:
- python, pipx, git, build-essential (for compiling)


Install WeLD from GitHub:

```bash
pipx install git+https://github.com/fjueic/WeLD.git
```

### Running the Widget Orchestrator

Run manually:

```bash
weld
```

Or, to run automatically on system startup:

#### Hyprland

Add the following to your `~/.config/hypr/hyprland.conf`:

```bash
exec-once = weld
```
If this does not work, give full path to `weld` binary. You can find it by running:

```bash
which weld
```

---

## Command Line Interface

Use `weldctl` in your terminal to manage widgets.

### Usage

```bash
weldctl <action> [widget]
```

| Argument | Description                                                                    |
|----------|--------------------------------------------------------------------------------|
| `action` | Required. Action to perform: `add`, `remove`, `list`, `restart`, `listactive`. |
| `widget` | Optional. Required for all actions except `list` and `listactive`.             |

---

## Using with a Vite Project

If you're using WeLD with a Vite-based frontend, you should bundle your widget as a single file.

1. Install the plugin:

```bash
npm install vite-plugin-singlefile --save-dev
```

2. Update your `vite.config.js`:

```js
import { viteSingleFile } from "vite-plugin-singlefile";

export default {
  plugins: [viteSingleFile()],
  // Other Vite config options...
};
```

