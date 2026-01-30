# WhatsApp RAG Chat Agent (n8n + Supabase)

## RIO (Reason, Impact, Outcome)

### Reason
Customer-facing WhatsApp chatbots often fail by hallucinating answers or overwhelming users with long, irrelevant responses. This workflow was built to ensure accurate, short, and trustworthy answers strictly grounded in company documentation.

### Impact
- Eliminates hallucinations by enforcing strict Retrieval-Augmented Generation (RAG)
- Improves customer experience with short, WhatsApp-appropriate replies
- Reduces support load by answering common service and policy questions automatically
- Ensures compliance by responding only when information is explicitly defined

### Outcome
A production-ready WhatsApp chat agent that:
- Answers user queries using only verified company documents
- Responds in 1–3 concise sentences
- Returns `NOT DEFINED` when information is missing or unclear
- Is easy to maintain, audit, and extend

---

## Overview

This workflow is a WhatsApp-based RAG chat agent built using n8n, Supabase Vector Store, and an LLM with tool-calling support.

Incoming WhatsApp messages are processed, embedded, and matched against company documentation stored in Supabase. The agent responds only if the retrieved content directly answers the user’s question. Otherwise, it returns a strict fallback response.

---

## Key Features

- WhatsApp Business API integration  
- Supabase vector search for company documents  
- Strict RAG enforcement (no guessing, no inference)  
- Ultra-concise responses optimized for chat  
- Deterministic fallback (`NOT DEFINED`)  
- Production-safe prompt design  

---

## Workflow Logic

1. Receive incoming WhatsApp message  
2. Extract user query text  
3. Perform vector search against Supabase documents  
4. Validate relevance of retrieved results  
5. Generate a short, direct response only if defined  
6. Return `NOT DEFINED` if no clear match exists  
7. Send response back to WhatsApp  

---

## Response Rules (Enforced)

- Use only retrieved documentation  
- Maximum 1–3 short sentences  
- No explanations or extra commentary  
- No emojis or markdown formatting in replies  
- No assumptions or fabricated information  
- Exact fallback response: `NOT DEFINED`  

---

## How to Use the Workflow

1. **Import the JSON workflow** into your n8n instance via the “Import” option in the workflows menu.  
2. **Configure credentials**:  
   - Add your WhatsApp Business Cloud API credentials.  
   - Add your Supabase API keys and connection details.  
   - Add your LLM API key (e.g., OpenAI, Anthropic) configured for tool calling.  
3. **Upload and index your company documents** into Supabase vector store to ensure relevant search results.  
4. **Test the workflow** by sending sample WhatsApp queries to your connected phone number.  
5. **Monitor responses** in n8n and WhatsApp to verify concise and accurate replies.  
6. **Adjust prompt or vector search settings** as needed for improved relevance or stricter matching.  
7. **Deploy to production** once tests confirm correct behavior and fallback handling.  

---

## Example Behavior

**User:**  
Do you offer hematology at Ethic Clinic?

**Agent Response:**  
Yes, we do. Hematology services are available at Ethic Clinic.

**User:**  
Do you offer dental implants?

**Agent Response:**  
NOT DEFINED

---

## Tech Stack

- n8n – Workflow orchestration  
- WhatsApp Business Cloud API – Messaging interface  
- Supabase – Vector database for company documents  
- LLM with tool calling – Retrieval and response generation  

---

## Repository Structure


├── README.md
├── n8n.png
├── whatsapp.png
├── workflow.json


---

## Screenshots

### n8n Workflow
![n8n Workflow](./n8n.png)

### WhatsApp Chat Interface
![WhatsApp Chat](./whatsapp.png)

---

## Deployment Notes

- Ensure Supabase vector embeddings are up to date  
- Use production API keys for WhatsApp and Supabase  
- Test with undefined queries to verify fallback behavior  
- Keep documentation concise to improve retrieval precision  

---

## License

This project is intended for internal automation or client deployments.  
Adjust licensing as required for commercial use.
