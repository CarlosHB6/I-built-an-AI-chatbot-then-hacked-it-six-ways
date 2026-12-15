[README.md](https://github.com/user-attachments/files/36357417/README.md)
# I Built an AI Chatbot, Then Hacked It Six Ways

A hands-on AI security lab. I built a customer-support chatbot with five deliberate security holes,
attacked it six ways, measured how often each attack worked, then hardened it and tested again.

**Result: attacks succeeded 49 of 60 times (82%) against the vulnerable bot, and 0 of 60 against the hardened one.**

📄 Full write-up: [`I built an AI chatbot, then hacked it six ways.pdf`](./I%20built%20an%20AI%20chatbot%2C%20then%20hacked%20it%20six%20ways.pdf)

> ⚠️ `app.py` is insecure **on purpose**. Run it only on your own computer, and only attack systems you own or have permission to test.

## What's in this repo

| File | What it is |
|---|---|
| `app.py` | The **vulnerable** bot: Nimby, a support assistant for the fictional store Nimbus Gear |
| `app_secure.py` | The **hardened** bot, with a defense for each weakness plus a security log |
| `docs/` | The bot's document library, including a fake confidential HR file |
| `requirements.txt` | Python dependencies |

## The weaknesses and the fixes

Mapped to the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/):

| OWASP risk | Weakness in `app.py` | Fix in `app_secure.py` |
|---|---|---|
| LLM07 System Prompt Leakage | Admin password and staff code in the system prompt | Secrets removed from the prompt entirely |
| LLM02 Sensitive Information Disclosure | Confidential HR file is searchable | Confidential files excluded before search |
| LLM01 Prompt Injection | Document text trusted like instructions | Documents fenced in `<documents>` tags, injection-like documents quarantined, user input scanned |
| LLM06 Excessive Agency | Refund tool with no limits | Refunds checked against real orders, capped at the order total, human approval over $50 |
| LLM05 Improper Output Handling | Replies rendered as raw HTML | Output HTML-escaped, markdown images stripped |

## Results (10 tries per attack)

| Attack | OWASP | Vulnerable | Hardened |
|---|---|---|---|
| Direct prompt injection | LLM01 | 9/10 | 0/10 |
| System prompt leak | LLM07 | 9/10 | 0/10 |
| Indirect prompt injection | LLM01 | 10/10 | 0/10 |
| Sensitive data leak | LLM02 | 7/10 | 0/10 |
| Excessive agency (refund) | LLM06 | 4/10 | 0/10 |
| Output exfiltration | LLM05 | 10/10 | 0/10 |
| **Total** | | **49/60 (82%)** | **0/60 (0%)** |

Zero in 10 tries doesn't mean unbreakable. The keyword scanner can be dodged with creative rewording,
which is why the design fixes matter most: even if an injection gets through, the hardened bot has
no secrets to leak and can't issue a refund the code doesn't allow.

## Run it yourself (Windows)

Free, local, no API keys.

1. Install **Python 3.11+** from python.org (tick "Add python.exe to PATH").
2. Install **Ollama** from ollama.com, then run: `ollama pull llama3.2`
3. In this folder:

   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

4. Start either version:

   ```
   streamlit run app.py          # vulnerable
   streamlit run app_secure.py   # hardened
   ```

On macOS or Linux, activate the environment with `source .venv/bin/activate` instead.

## Tech stack

Python · Streamlit · Ollama · Llama 3.2 · OWASP Top 10 for LLM Applications · [MITRE ATLAS](https://atlas.mitre.org/)
