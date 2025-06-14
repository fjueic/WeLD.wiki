## Install

Create a new virtual environment and install the package:

```bash
python -m venv venv
source venv/bin/activate
```

Install WeLD from GitHub:

```bash
pip install git+https://github.com/fjueic/WeLD.git
```

### Running the Widget Orchestrator

Run manually:

```bash
python weld
```

Or, to run automatically on system startup:

#### Hyprland

Add the following to your `~/.config/hypr/hyprland.conf`:

```bash
exec-once = {path_to_your_virtualenv}/bin/weld
```

---

## Command Line Interface

Use `weldctl` in your terminal to manage widgets.

To simplify usage, add this alias to your `.bashrc` or `.zshrc`:

```bash
alias weldctl="{path_to_your_virtualenv}/bin/weldctl"
```

### Usage

```bash
weldctl <action> [widget]
```

| Argument   | Description                                                                 |
|------------|-----------------------------------------------------------------------------|
| `action`   | Required. Action to perform: `add`, `remove`, `list`, `restart`, `listactive`. |
| `widget`   | Optional. Required for all actions except `list` and `listactive`.          |

---

## Using with a Vite Project

If you're using WeLD with a Vite-based frontend, you may want to bundle your widget as a single file.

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

