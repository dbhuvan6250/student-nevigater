<<<<<<< HEAD
=======
>>>>>>> a2e56e5<<<<<<< HEAD
# student-nevigater
student scheme nevigater
=======
# CIVIX – Student Scholarship Navigator

## Features
- Flask application with SQLite student profile storage.
- Scholarship directory loaded from `data/schemes.csv` (the cleaned dataset from the supplied project).
- Preliminary matching by state, category, course/education level, gender and known income ceiling.
- Responsive home page, registration, recommendations and directory.
- Floating CIVIX assistant with local FAQ answers; optional OpenAI-compatible live answers.

## Run locally (Windows / VS Code)
1. Extract this ZIP. Open the `CIVIX_Improved` folder in VS Code.
2. Open Terminal → New Terminal.
3. Create a virtual environment: `py -m venv .venv`
4. Activate: `.venv\Scripts\activate`
5. Install: `pip install -r requirements.txt`
6. Run: `python app.py`
7. Open `http://127.0.0.1:5000` in your browser.

## Optional live AI chatbot
Set environment variable `OPENAI_API_KEY` before starting the app. Optionally set `OPENAI_MODEL` (default `gpt-4o-mini`). Without a key, the FAQ assistant continues to work. Never put API keys in frontend JavaScript or commit them to GitHub.

## Important data notes
The supplied dataset contains 246 rows and 13 columns. It is copied as-is to `data/schemes.csv`; records have not been independently verified. Some fields contain `As per notification`. These are shown as items to verify, not as confirmed eligibility. The matching engine is a preliminary filter, not an official eligibility decision. Verify all current rules, deadlines, award values and application links on official government portals.

Student personal details are stored in local `civix.db`. This starter build is for local development/demo use. Before public deployment, configure a strong `CIVIX_SECRET_KEY`, HTTPS, CSRF protection, access controls, a privacy notice and a data-retention/deletion process. Do not collect Aadhaar numbers, passwords, OTPs or bank PINs.
>>>>>>> a2e56e5 (Initial improved CIVIX student scholarship navigator)
