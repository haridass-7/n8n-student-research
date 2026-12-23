# Student Research Assistant (n8n Workflow)

An AI-powered **Student Research Assistant** built with **n8n**. This workflow uses an interactive chat interface connected to an AI Agent that remembers conversation context and fetches external information (such as Wikipedia) via HTTP requests to help students research topics quickly.

---

## Workflow Architecture

The workflow consists of the following nodes:

1. **Chat Trigger (`chat`)** – Starts the workflow when a user sends a message in the built-in chat interface.
2. **AI Agent** – Orchestrates the conversation, decides when to use external tools, and generates responses.
3. **OpenAI Chat Model** – Powers the AI Agent's reasoning and natural language responses.
4. **Simple Memory** – Maintains session-based conversation history so the assistant can handle follow-up questions.
5. **HTTP Request Tool** – Enables the AI Agent to query external APIs/resources (e.g., Wikipedia) to retrieve up-to-date information.

---

## Features

- **Interactive Chat UI:** Built-in n8n chat window for seamless Q&A.
- **Context Awareness:** Remembers previous messages in the current session via Simple Memory.
- **External Knowledge Retrieval:** Uses the HTTP Request tool to fetch external data dynamically.
- **Easy to Extend:** You can easily swap the LLM provider or attach additional tools to the AI Agent.

---

## Prerequisites

- An **n8n** account (n8n Cloud or self-hosted).
- An **OpenAI API key** for the OpenAI Chat Model node.

---

## Setup & Installation

1. **Download the Workflow**
   - Export or clone this repository to get the workflow `.json` file.

2. **Import into n8n**
   - Open your n8n instance.
   - Click on **Add workflow** → click the menu (`...`) in the top right → select **Import from File**.
   - Choose the `.json` file from this repository.

3. **Configure Credentials**
   - Open the **OpenAI Chat Model** node.
   - Add or select your OpenAI API credentials.

4. **Verify the HTTP Request Tool**
   - Open the **HTTP Request** node and ensure the target API URL and parameters match your desired research source (e.g., Wikipedia API).

5. **Test & Publish**
   - Click **Open chat** (or use the Chat panel at the bottom) to test the assistant.
   - Once verified, toggle the workflow to **Active** / click **Publish**.

---

## Usage Example

1. Open the chat window.
2. Ask a research question (e.g., *"Tell me about the history of the internet"* or *"Summarize quantum computing from Wikipedia"*).
3. Ask follow-up questions—the assistant will keep the context of your session using Simple Memory.

---

## Screenshot

![Workflow Screenshot](<img width="1394" height="814" alt="Screenshot (24)" src="https://github.com/user-attachments/assets/fcd82b07-8932-48cf-add5-3e5ab5df3ae4" />
)
*(Replace `./screenshot.png` with the actual path to your screenshot in the repository.)*

---

## License

This project is open source and available under the [MIT License](LICENSE).
