# An R environment for Python Programmers

This repository is an example of how to configure an R environment in a familiar way for a Python data-science (like me). It uses the following technologies:

* [rv](https://a2-ai.github.io/rv-docs/) for package/environment management (like [uv](https://docs.astral.sh/uv/))
* [quarto](https://quarto.org/) for a notebook environment (like [jupyter](https://jupyter.org/))
* [Positron](https://positron.posit.co/) for an IDE (like [VSCode](https://code.visualstudio.com/))
* [air](https://posit-dev.github.io/air/) for code formatting (like [ruff](https://docs.astral.sh/ruff/))

## Quickstart

Prerequisites:

* R, Quarto, Positron, and rv have been installed.

Then, clone the repository:

```bash
# assume you have cloned this git repository in this location
cd ~/dev/rv_quarto

# run rv sync.
rv sync
```

Now, all packages are installed. You can write code as you normally would.

### Positron Settings

Install the air extension:

* https://open-vsx.org/extension/posit/air-vscode

Ensure you have this setting enabled, (edit `Update User Setting (JSON)` in the [Command Palette](https://positron.posit.co/command-palette.html)):

```json
{
    "[r]": {
        "editor.formatOnSave": true,
        "editor.defaultFormatter": "Posit.air-vscode"
    },
    "[quarto]": {
        "editor.formatOnSave": true,
        "editor.defaultFormatter": "quarto.quarto"
    },
    "positron.quarto.inlineOutput.enabled": true
}
```
