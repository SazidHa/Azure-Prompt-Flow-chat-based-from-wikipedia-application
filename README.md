# Chat with Wikipedia

This is a companion sample flow to "Ask Wikipedia". It demonstrates how to create a chatbot that can remember previous interactions and use the conversation history to generate next message.

## What you will learn

In this flow, you will learn
- how to compose a chat flow.
- prompt template format of LLM tool chat API. Message delimiter is a separate line containing role name and colon: "# system:", "# user:", "# assistant:".
See <a href="https://platform.openai.com/docs/api-reference/chat/create#chat/create-role" target="_blank">OpenAI Chat</a> for more about message role.
    ```jinja
    # system:
    You are a chatbot having a conversation with a human.

    # user:
    {{question}}
    ```
- how to consume chat history in prompt.
    ```jinja
    {% for item in chat_history %}
    # user:s
    {{item.inputs.question}}
    # assistant:
    {{item.outputs.answer}}
    {% endfor %}
    ```

## Tools used in this flow
- LLM tool
- Python tool

# Prompt Flow – Chat Application (Local Setup)

This project uses **Azure Prompt Flow** to run a chat-based application locally using Azure OpenAI.

---

## 🚀 Prerequisites

Make sure you have the following installed:

* Python **3.9 – 3.11**
* VS Code (recommended)
* Azure CLI (optional, for deployment)
* Prompt Flow SDK

Install Prompt Flow:

```bash
pip install promptflow promptflow-tools
```

---

## 📁 Project Structure

```
.
├── flow.dag.yaml        # Main flow definition
├── connection.yaml      # Azure OpenAI connection config
├── .env                 # Environment variables (optional)
├── requirements.txt     # Python dependencies
```

---

## 🔐 Step 1: Set Up Environment Variables (Optional)

Create a `.env` file:

```env
AZURE_OPENAI_API_KEY=<your-api-key>
AZURE_OPENAI_ENDPOINT=https://<your-resource>.openai.azure.com/
AZURE_OPENAI_API_VERSION=2024-02-15-preview
```

---

## 🔗 Step 2: Create Prompt Flow Connection

Create a `connection.yaml` file:

```yaml
name: OpenAITrail
type: azure_open_ai
api_key: "<your-api-key>"
api_base: "https://<your-resource>.openai.azure.com/"
api_version: "2024-02-15-preview"
```

Then run:

```bash
pf connection create -f connection.yaml
```

Verify:

```bash
pf connection list
```

---

## ⚠️ Important Notes

* The connection name (`OpenAITrail`) must **exactly match** what is used in `flow.dag.yaml`
* Do **not** leave placeholder values like:

  ```
  https://your-resource.openai.azure.com/
  ```
* `.env` alone does **not** create a Prompt Flow connection

---

## ✅ Step 3: Validate the Flow

```bash
pf flow validate --source .
```

---

## ▶️ Step 4: Run the Flow

### Run once (test mode):

```bash
pf flow test --flow .
```

### Run with Chat UI:

```bash
pf flow test --flow . --ui
```

This opens a browser where you can chat with the model.

---

## 🌐 Step 5: Serve as Local API

```bash
pf flow serve --source . --port 8080
```

Access via:

```
http://localhost:8080
```

---

## 🧠 Chat Behavior

To enable multi-turn chat, your flow should include:

```yaml
inputs:
  question:
    type: string
    is_chat_input: true

  chat_history:
    type: list
    is_chat_history: true
```

And your prompt should use both:

```
{{chat_history}}
{{question}}
```

---

## 🐛 Troubleshooting

### ❌ ConnectionNotFoundError

* Ensure connection name matches exactly
* Run:

  ```bash
  pf connection list
  ```

---

### ❌ CLI Error: missing --flow

Use:

```bash
pf flow test --flow .
```

NOT:

```bash
pf flow test --source .
```

---

### ⚠️ RequestsDependencyWarning

Optional fix:

```bash
pip install "urllib3<2" "charset_normalizer<3"
```

---

## 📌 Next Steps

* Add retrieval (RAG) to chat with your own data
* Build a frontend (Streamlit, React, etc.)
* Deploy to Azure AI / Azure ML

---

## 🙌 Summary

You now have:

* A working Prompt Flow
* Azure OpenAI connection
* Local chat interface
* Optional API endpoint

---

Feel free to extend this project into a full chatbot or AI application 🚀

