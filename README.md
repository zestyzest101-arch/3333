# LifeLink — Community Welfare Platform

**Connecting Needs. Empowering Lives.**

LifeLink is a Streamlit community-welfare prototype connecting people with food assistance, education support, healthcare information, volunteers, NGOs and community events.

## Features
- Account registration and login
- Food, education and healthcare assistance request forms
- NGO directory
- Volunteer network and community events
- Request tracking, notifications and impact dashboard
- Predefined FAQ chatbot with English and Tamil answers

## Chatbot
The LifeLink Chatbot uses a list of predefined questions and reviewed answers. It does not use a generative AI model, external AI provider, API key, or paid inference service.

## Exact repository layout
Keep these files and folders at the **root** of your GitHub repository:

```text
app.py
requirements.txt
README.md
.gitignore
.streamlit/
  config.toml
database/
  __init__.py
  db.py
services/
  __init__.py
  chatbot.py
  i18n.py
tests/
  __init__.py
```

Do not put the project inside an extra nested `LifeLink/` directory unless you also change the Streamlit main-file path accordingly. For the layout above, the Streamlit main-file path is `app.py`.

## Deploy on Streamlit Community Cloud
1. Create a GitHub repository.
2. Extract the ZIP and upload **all contents** of the extracted folder to the repository root. Do not upload the ZIP itself.
3. Deploy the repository on Streamlit Community Cloud.
4. Set Main file path to `app.py`.
5. No AI-related Streamlit Secrets are needed.

## Run locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Prototype and safety notes
- SQLite is used for this prototype. Hosted ephemeral storage may not persist reliably across restarts or redeployments; use managed persistent storage for a real deployment.
- Use fictional test details. Do not enter passwords used elsewhere, government ID numbers, or unnecessary sensitive information.
- Healthcare content is informational only and is not diagnosis or treatment advice.
- LifeLink is not an emergency response service and does not guarantee assistance.
