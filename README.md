# 🧠 AI Tutor MCP Toolkit

An interactive AI-powered tutor built using **Gradio** with **MCP (Model Context Protocol)** support. This toolkit allows users (and LLMs) to interact with educational tools via a simple UI or standardized MCP endpoints.

---

## 🚀 Features

* 📚 Explain concepts at different levels (1–5)
* 🎛️ Interactive UI using Gradio Blocks
* 🔌 MCP-compatible server
* 🤖 Easily integrable with LLM agents and multi-agent systems

---

## 🏗️ Project Structure

```
.
├── app.py              # Main application file
├── README.md           # Project documentation
└── requirements.txt    # Dependencies
```

---

## ⚙️ How It Works

### 1. Gradio UI

* Uses `gr.Blocks()` to create a custom interface
* Includes:

  * Text input (concept/question)
  * Slider (explanation level)
  * Button (trigger function)
  * Output display

### 2. MCP Server

When launched with:

```python
launch(mcp_server=True)
```

The app exposes:

* `/mcp/manifest.json` → Tool definitions
* `/mcp/action` → Tool execution endpoint

---

## 🔄 Application Flow

1. User enters a concept/question
2. Selects explanation level (1–5)
3. Clicks **Explain**
4. Backend function processes input
5. Output is displayed in UI

OR (via MCP):

1. Model reads `/mcp/manifest.json`
2. Chooses tool (`explain_concept`)
3. Sends request to `/mcp/action`
4. Receives structured response

---

## 🧪 Example Code Snippet

```python
with gr.Blocks() as demo:
    gr.Markdown("# AI Tutor MCP Toolkit – Demo Console")

    with gr.Tab("Explain Concept"):
        q = gr.Textbox(label="Concept / Question")
        lvl = gr.Slider(1, 5, value=3, step=1, label="Explanation Level")
        out1 = gr.Markdown()

        gr.Button("Explain").click(
            explain_concept,
            inputs=[q, lvl],
            outputs=out1
        )
```

---

## ▶️ Running the App

```python
if __name__ == "__main__":
    print("Starting AI Tutor MCP Toolkit on port 7860…")
    build_demo().launch(
        server_name="0.0.0.0",
        server_port=7860,
        mcp_server=True
    )
```

---

## 🌐 Access the App

After running:

* UI: http://localhost:7860
* MCP Manifest: http://localhost:7860/mcp/manifest.json
* MCP Action Endpoint: http://localhost:7860/mcp/action

---

## 🧠 Key Concepts

### 🔹 Gradio

Used to quickly build web-based interfaces for Python functions.

### 🔹 MCP (Model Context Protocol)

Standardizes how LLMs interact with external tools:

* Discover tools via manifest
* Execute via action endpoint

---

## 🔌 Integration Use Cases

* Multi-agent systems (MoA)
* Tool-augmented LLMs
* Educational assistants
* Research prototypes

---

## 🛠️ Future Improvements

* Add more tools (quiz, summarization, translation)
* Integrate LLM backend (OpenAI / local models)
* Add authentication for API access
* Improve UI with multiple tabs

---

## 📦 Requirements

```bash
pip install gradio
```

---

## 👨‍💻 Author

Built as part of an AI + MCP experimentation project.

---

## 📜 License

MIT License
