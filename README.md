# Breakup Recovery Assistant

Multimodal Streamlit application built with Agno and Gemini 2.5 Pro that coordinates four agent personas to generate supportive guidance, closure drafts, a 7 day routine, and direct feedback from text and optional chat screenshots.

Live demo: https://breakuprecovery01.streamlit.app/

## Architecture

`app.py` initializes four `agno.agent.Agent` instances backed by `gemini-2.5-pro`:

1. `Therapist Agent`: Empathy and emotional validation from text and screenshot context.
2. `Closure Agent`: Drafts unsent message templates and reflection exercises.
3. `Routine Planner Agent`: Structures a 7 day recovery schedule and habit checklist.
4. `Brutal Honesty Agent`: Uses `DuckDuckGoTools` for direct, objective perspective.

Processing requires checking the on screen privacy consent box before any text or image (`AgnoImage`) is sent to the model. Agents adapt output language to English, Hindi, or Hinglish based on user input.

## Running Locally

```bash
git clone https://github.com/umeshrai01/breakup_recovery.git
cd breakup_recovery
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Set your Gemini API key via environment variable or `.env` (Streamlit Cloud uses `st.secrets["gemini_api_key"]`):

```env
GEMINI_API_KEY=your_gemini_api_key
```

Start the app:

```bash
streamlit run app.py
```
