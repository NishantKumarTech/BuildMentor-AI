# BuildMentor AI
Independent interview MVP, not affiliated with Masters' Union.

## Local run (Windows)
Open terminal in this folder:
```
python -m pip install -r requirements.txt
python -m streamlit run app.py
```
Enter your Gemini API key in the sidebar. Obtain one at https://aistudio.google.com/apikey. Change the model if unavailable.

## Deploy
Create a GitHub repository and upload app.py, requirements.txt, README.md and .gitignore. Go to https://share.streamlit.io/, create an app from the repository and select app.py. In advanced settings / secrets, set `GEMINI_API_KEY = "your-key"` if you want a shared key (public visitors can consume its quota); otherwise visitors enter their own keys. Never commit keys. Open the public URL and test both tabs.

## Architecture
Student input -> Streamlit -> Gemini planner (validated Plan schema) -> Gemini reviewer (validated Review schema) -> if score below 80, revise once and review again -> display/export. Technical mentor is a separate LLM call. This is a bounded agentic workflow, not autonomous multi-agent infrastructure. No RAG, database, authentication or code execution is implemented.

## Demo
Use the default RAG project idea, generate a plan, explain the architecture and review threshold, then ask the mentor why a retrieval system returns irrelevant chunks. Explain that AI scores are subjective and need human evaluation. Show the GitHub source and public URL only after deployment succeeds.

## Verification
Test valid idea, empty input, missing/invalid API key, API quota errors, mentor question and JSON export. Test both review branches when possible. This source has not been live API tested or deployed by ChatGPT.
