Raj AI Agent
A personal Python AI agent. This single-file version requires Python 3.10+ and no external packages.
Run
python raj_ai.py
By default, it connects to OpenRouter free-model routing. Create a key at https://openrouter.ai/keys and enter it in the hidden prompt. The free service is rate-limited and may be unavailable. Do not use your ChatGPT password or paste keys into GitHub.
Offline calculator, notes and tasks (no API key needed):
python raj_ai.py --provider demo
Optional direct DeepSeek and Claude providers may charge for API use:
python raj_ai.py --provider deepseek --allow-paid
python raj_ai.py --provider claude --model YOUR_VALID_CLAUDE_MODEL_ID --allow-paid
Only use paid models if you accept their costs.
Mobile
Use a Python environment on Android or upload the standalone Python file into a Google Colab runtime. In Colab, after uploading the Python file to the runtime, run %run raj_ai.py in a notebook cell.
Commands
/help — show all commands
/calc 25*4 — calculator
/note Review lecture — save a note
/notes — list notes
/task Study Python — add a task
/tasks — list tasks
/done 1 — mark task complete
/time — runtime time
/clear — clear chat history
/reset — clear history, notes and tasks after confirmation
/quit — exit
Privacy
Local data is stored at ~/.raj_ai/raj_ai.sqlite3 (not encrypted; outside the GitHub project). Colab runtime data can disappear after its session disconnects. Cloud messages and optional recent history are sent to your selected provider. Run with --no-history to disable chat history storage/sending. Never commit .env, API keys or private data. GitHub stores source code; it doesn't automatically run this agent. The starter supports allowed local tools, not browser or background automation.
