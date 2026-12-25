[← All four projects](https://github.com/leodecarlo/AI-Tools-for-Research#readme) · [Scientific computing plugins](../README.md)

# Rnote to LaTeX

Convert a selected `.rnote` document into editable LaTeX and compile a PDF when the session has a TeX engine. Use a local file in Codex or Google Antigravity, or attach a file in ChatGPT online.

The plugin is listed as **Rnote to LaTeX** and its ID is `rnote-to-latex`.

> Convert `Class notes.rnote` in `C:\Courses\Physics\Week 4` to LaTeX and PDF. Put both files in the current workspace.

The LaTeX and PDF preserve the original language, page orientation, wording, suggestions, formulas, calculations, units, and notation. The workflow corrects obvious spelling typos and clear scientific mistakes directly and recreates the diagrams in TikZ. The deliverables contain the source material with those corrections, free of editorial notes or correction summaries. You can specify a different language or orientation, a destination, or a page range.

An exercise and its supplied solution share a page when the layout has room for both at a comfortable reading size.

## Get the plugin

The plugin files are available to collaborators in the private scientific computing repository. Use its `plugins/rnote-to-latex` folder for the installation steps below.

<details>
<summary>For collaborators with repository access</summary>

[Open the plugin folder](https://github.com/AI-Tools-for-Research/Plugins-for-Mathematical-Physics-and-Scientific-Computing/tree/main/plugins/rnote-to-latex)

</details>

## Requirements

- A local Codex or Antigravity session that can run Python, view local images, and read the chosen source folder.
- Python 3.10+ and Pillow. Use `python -m pip install Pillow` if Pillow is missing. On systems where `python` is named `python3`, use that command instead.
- Install `pypdf` with `python -m pip install pypdf` to check the compiled PDF orientation automatically against the source. When it is unavailable, the agent checks the PDF orientation directly.
- A LaTeX distribution such as TeX Live or MiKTeX with `pdflatex` or `lualatex` on the shell path.
- The helper uses native Rnote export when `rnote-cli` is available. The included Python renderer handles the tested Rnote 0.13 file and compatible 0.14 files with supported stroke types. Use the Rnote app's page export if the helper flags an unsupported item.

## Install in Codex

Extract the ZIP. To use the portable skill in one workspace, copy the complete `skills/rnote-to-latex` directory into `<workspace>/.agents/skills/`, then start a new session and select `$rnote-to-latex`.

To install it as a plugin, extract the package to `plugins/rnote-to-latex/` inside a local marketplace folder. Set the marketplace entry in that folder's `.agents/plugins/marketplace.json`, merging it with any existing entries.

```json
{
  "name": "rnote-workflows",
  "plugins": [
    {
      "name": "rnote-to-latex",
      "source": { "source": "local", "path": "./plugins/rnote-to-latex" },
      "policy": { "installation": "AVAILABLE", "authentication": "ON_INSTALL" },
      "category": "Productivity"
    }
  ]
}
```

From the marketplace folder, run the following in a Codex CLI version with `plugin add`. You can also install **Rnote to LaTeX** from the desktop app's Plugins browser after registering the marketplace.

```sh
codex plugin marketplace add .
codex plugin add rnote-to-latex@rnote-workflows
```

Open a new local conversation and choose **Rnote to LaTeX**. [OpenAI plugin packaging guide](https://developers.openai.com/plugins/build/plugins)

## Use in ChatGPT online

Select **Rnote to LaTeX** in a chat with file uploads and Python enabled. Attach the `.rnote` file or put it in a ZIP if the uploader does not accept its extension. If the session cannot render the attachment, export that note from Rnote as page images and attach those. Online PDF compilation requires a TeX engine in the session. [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)

## Install in Antigravity

For the desktop app or IDE, put the extracted `rnote-to-latex` folder inside `<workspace>/.agents/plugins/` and open that workspace in Antigravity. Start a new conversation and use `/rnote-to-latex`, then give the folder and exact filename.

With the Antigravity CLI, pass the extracted plugin folder to `agy`.

```sh
agy plugin validate ./rnote-to-latex
agy plugin install ./rnote-to-latex
```

The workspace skill installation described above also works in Antigravity. [Antigravity plugin guide](https://antigravity.google/docs/build-plugins/) · [Antigravity skills guide](https://antigravity.google/docs/skills/)
