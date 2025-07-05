# 🛠️ Plugin Configuration Guide

This guide walks you through all configuration options for
the **AI Image OCR Plugin**.

---

## 🔍 Provider Selection

Choose from one of the supported OCR providers:

- **OpenAI GPT-4o**
- **OpenAI GPT-4o Mini**
- **OpenAI GPT-4.1**
- **OpenAI GPT-4.1 Mini**
- **OpenAI GPT-4.1 Nano**
- **Google Gemini 2.5 Flash**
- **Google Gemini 2.5 Flash-Lite Preview 06-17**
- **Google Gemini 2.5 Pro**
- **Ollama (local)**
- **LMStudio (local)**
- **Custom OpenAI-compatible**

Each provider will show a short description when selected.
Based on the provider type, additional configuration fields will appear.

---

## 🔐 API Keys

Depending on the provider, you'll need to supply:

- **OpenAI**: `OpenAI API Key` (e.g., `sk-...`)
- **Gemini**: `Gemini API Key` (e.g., `AIza...`)
- **Custom**: Optional `API Key`

---

## 🧠 Custom Provider Configuration

When using the **Custom** provider:

- `Custom Provider Friendly Name`: Optional name to display in results.
- `API Endpoint`: Full URL to `/chat/completions` endpoint.
- `Model Name`: ID of the model to use.
- `Model Friendly Name`: Optional name to display in results.
- `API Key`: Optional key if the server requires it.

---

## 🖥️ Local Provider Settings

### Ollama

- `Server URL` (e.g., `http://localhost:11434`)
- `Model Name` (e.g., `llama3.2-vision`, `llava`)
- `Model Friendly Name` (optional)

⚠️ You must specify a valid vision-capable model.

### LMStudio

- `Server URL` (e.g., `http://localhost:1234`)
- `Model Name` (e.g., `google/gemma-3-4b`, `qwen/qwen2.5-vl-7b`)
- `Model Friendly Name` (optional)

⚠️ You must specify a valid vision-capable model.

---

## 🖼️ Single Image Extraction Settings

### Custom Prompt

An optional prompt to guide the model's behavior when
extracting text from a single image.

### Header Template

Optional Markdown that will be prepended to extracted text.

Supports:

- `{{placeholder}}` variables (see [Templating](./Templating.md) for details)

Example:

```md
### Extracted on {{YYYY-MM-DD}} at {{HH:mm:ss}}

```

### Footer Template

Optional Markdown that will be appended to the extracted text.

Supports:

- `{{placeholder}}` variables (see [Templating](./Templating.md) for details)

Example:

```md

Extracted using {{provider.name}} {{model.name}}
---

```

### Output to New Note

- **Output to New Note**  
  If enabled, the extraction results will be saved to a new note
  instead of appending to the current note.

  Additional options will appear:

- **Note folder path**  
  Folder to save the extraction results.  
  Relative to vault root (e.g., `OCR Notes`).  
  Supports `{{placeholder}}` variables (see [Templating](./Templating.md) for details).

- **Note name template**  
  Template for the filename of the output note.  
  Example: `OCR {{YYYY-MM-DD}} - {{image.name}}`
  Supports `{{placeholder}}` variables (see [Templating](./Templating.md) for details).

- **Batch append if file exists**  
   If enabled, appends to the note if it already exists instead of
  creating a new one.

---

## 📦 Batch Image Extraction Settings

Batch extraction settings control how the plugin behaves when processing
multiple images at once.

### Batch Custom Prompt

Optional prompt to guide the model's behavior when
performing **batch extraction**.

Example:

```text
Extract all visible text from each image.
```

### Batch Header Template

Optional Markdown placed **before** the complete extracted batch.

Supports:

- `{{placeholder}}` variables (see [Templating](./Templating.md) for details)

Example:

```md
### Extracted on {{YYYY-MM-DD}} at {{HH:mm:ss}}

```

### Per-Image Header Template

Optional Markdown placed **before** the extracted text
for each image in batch mode.

Supports:

- `{{placeholder}}` variables (see [Templating](./Templating.md) for details)

Example:

```md
### {{image.filename}} - {{MMMM Do YYYY, h:mm:ss a}}

```

### Per-Image Footer Template

Optional Markdown placed **after** the extracted text
for each image in batch mode.

Supports:

- `{{placeholder}}` variables (see [Templating](./Templating.md) for details)

Example:

```md

{{image.name}}.{{image.extension}}

---

```

### Batch Footer Template

Optional Markdown placed **below** the extracted batch text.

Supports:

- `{{placeholder}}` variables (see [Templating](./Templating.md) for details)

Example:

```md
End of extracted text for {{provider.name}} {{model.name}}

```

### Batch Output Settings

- **Output to New Note**  
  If enabled, the batch extraction results will be saved to a new note
  instead of appending to the current note.

  Additional options will appear:

- **Batch note folder path**  
  Folder to save the batch extraction results.  
  Relative to vault root (e.g., `OCR Notes`).  
  Supports `{{placeholder}}` variables (see [Templating](./Templating.md) for details).

- **Batch note name template**  
  Template for the filename of the batch output note.  
  Example: `Batch OCR {{YYYY-MM-DD}}`
  Supports `{{placeholder}}` variables (see [Templating](./Templating.md) for details).

- **Batch append if file exists**  
   If enabled, appends to the note if it already exists instead of
  creating a new one.

---

## 💡 Tip

> When you select an image embed in the editor (e.g., `![[image.png]]`)
> and run extraction, the plugin **replaces the embed directly**
> with the output.  
> This bypasses the _Output to New Note_ and _Header Template_ settings above.
>
> To extract text from an image without replacing the embed, just position the cursor after the embed and run the extraction command.
