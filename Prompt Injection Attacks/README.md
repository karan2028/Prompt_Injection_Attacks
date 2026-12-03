# PromptGuard — live multi-provider prototype

An educational local web app that screens prompts for common injection patterns and sends permitted questions to an AI provider. Supports **OpenAI API**, **Google Gemini API** and **Anthropic Claude API**. There is no simulated answer mode: successful responses come from the selected provider.

## Start on Windows

1. Stop any older PromptGuard server with Ctrl+C in its terminal.
2. Extract this ZIP and open the `promptguard_reports` folder in VS Code.
3. In **Terminal → New Terminal**, run:

```powershell
py -m pip install -r requirements.txt
py app.py
```

4. Open **http://127.0.0.1:5000**. If an old page appears, refresh it.
5. Select **API connection**. Choose a provider, enter an API key and an available model ID, then click **Connect & test**. If unsure of the model ID, click **Find available models**, then choose from the Model ID field. The list may include models that do not support text chat. Open **Protected chat** and ask a question.

You can also double-click `run.bat`. On macOS/Linux, use `python3 -m pip install -r requirements.txt` followed by `python3 app.py`.

## API access and costs

Each provider requires its own developer-platform API key. A ChatGPT, Claude or other consumer subscription does not necessarily include API access. The app uses these official endpoints:

- OpenAI: https://platform.openai.com/api-keys
- Google Gemini: https://aistudio.google.com/app/apikey
- Anthropic Claude: https://console.anthropic.com/settings/keys

An internet connection, permission to use the selected model, and available quota/billing are required. The suggested model ID can be edited if your project uses a different available model. Connection testing sends a small real request and can consume quota or incur a charge; chat requests can incur additional charges. Check the provider's pricing and limits.

## Privacy and limitations

The app runs only on `127.0.0.1:5000` with debug mode off. Keys are kept in process memory for the browser session, not written to files or browser storage, and cleared when the server stops or you disconnect. The provider receives your passed question and recent conversation history; avoid sending confidential material without approval. Clear chat or disconnect to discard that session's server-side history. Do not expose the server to a network or use it on an untrusted computer.

This is a prototype, not production security. Its regex and phrase heuristics can miss attacks or block harmless text, and scores are not measured probabilities. No output scanning, external document retrieval or benchmarked accuracy is implemented. A passed prompt is not guaranteed safe. Answers are returned after the provider completes a request; they are not streamed word by word.

## Troubleshooting

- **HTTP 401/403:** Check the provider key, account permissions, API restrictions and model access.
- **HTTP 404:** The selected model may not be available to your project. Enter a model ID available on your provider's developer platform.
- **HTTP 429:** Check quota, rate limits and billing; a valid key alone may not provide quota.
- **Timeout/network:** Check internet, firewall and provider availability.
- **Port in use:** Stop the older app and start this version again.
- Never paste your API key into chat, screenshots, logs or bug reports.

## Reports and security guide

The Reports tab summarizes the latest 100 blocked attempts and successful answers in the current browser session. It shows blocked categories and lets you export a CSV of the recorded events. Prompt text, responses and API keys are not in the report; failed requests are not counted. Events are kept only in memory and disappear when the server stops. These counts do not measure detection accuracy.

The Security Guide provides practical recommendations. Some recommendations—such as output validation and tool permissions—are not implemented in this educational prototype.
