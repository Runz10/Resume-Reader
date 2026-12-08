# Resume Reader

A web-based recruitment and resume screening system built with **PHP**, **MySQL**, and **Python**, integrating the **Google Gemini API** and **scikit-learn** to parse resumes, score candidates against job requirements, compare applicants, generate interview questions, and manage interview scheduling.

## Features

- **User Authentication:** Registration, login, and email verification code password reset (`login.html`, `login.php`, `register.php`, `send_code.php`, `update_password.php`).
- **Recruitment Dashboard:** Central hub with quick actions and a live support chat widget (`dashboard.php`, `chatbot_widget.php`).
- **Resume Upload & Extraction:** Upload PDF or DOCX resumes (`uploadResume.php`, `dragResume.php`, `uploadProcess.php`) with real-time progress tracking (`check_progress.php`). Uses `extract_resume.py` (with `PyPDF2`, `python-docx`, Gemini API, and a Naive Bayes gender model) to extract structured candidate details.
- **Candidate Scoring & Reports:** Scores candidates against job positions and generates evaluation reports (`candidateScoring.php`, `report.php`, `generate_report.py`, `process_report_action.php`) with PDF export support.
- **AI Candidate Comparison:** Compares multiple selected candidates side-by-side against job requirements using Gemini (`compare.php`, `compare_ai.php`, `compare_candidates.py`).
- **Job Positions & Departments:** Create, update, delete, and search job positions and departments (`jobPosition.php`, `jobDepartment.php`, `cud_job.php`, `cud_department.php`).
- **Outreach & Interview Calendar:** Drafts acceptance/rejection emails (`generate_email.py`, `get_email_draft.php`), sends outreach (`send_outreach.php`), generates tailored interview questions (`generate_questions.py`), and displays scheduled interviews in FullCalendar (`calendar.php`, `get_interviews.php`).
- **Analytics:** Pipeline metrics and breakdowns by job position and department (`analytics.php`).
- **Telegram Support Widget:** Sends user/guest support requests to Telegram and polls for replies (`send_support_message.php`, `check_reply.php`).

## Tech Stack

- **Web / Server:** PHP (`mysqli`), HTML, CSS, JavaScript
- **Database:** MySQL (default database name: `resume_reader`)
- **Python Scripts & ML/NLP:** Python 3, Google Gemini REST API (`generativelanguage.googleapis.com`), `scikit-learn` (TF-IDF cosine similarity & Naive Bayes), `pandas`, `PyPDF2`, `python-docx`, `requests`, `python-dotenv`, `mysql-connector-python`
- **Frontend Libraries:** Font Awesome, FullCalendar, `html2pdf.js`

## Project Structure

- **PHP Pages & Endpoints:** `dashboard.php`, `uploadResume.php`, `candidateScoring.php`, `compare.php`, `analytics.php`, `calendar.php`, `jobPosition.php`, `jobDepartment.php`, `report.php`, `connection.php`, and supporting API/CRUD scripts.
- **Python Workers:**
  - `extract_resume.py` — Extracts text and structured fields from uploaded PDF/DOCX resumes.
  - `generate_report.py` — Calculates candidate-to-job match scores and generates AI summaries.
  - `compare_candidates.py` — Compares shortlisted candidates using Gemini.
  - `generate_questions.py` — Generates interview questions for scheduled candidates.
  - `generate_email.py` — Generates acceptance and rejection email drafts.
  - `train_gender_model.py` — Trains `gender_model.pkl` and `gender_vectorizer.pkl` from `name_arab.csv`, `name_british.csv`, and `name_indian.csv`.

## Setup

### 1. Prerequisites
- PHP + Apache web server (e.g., XAMPP)
- MySQL Server
- Python 3

### 2. Install Python Dependencies
```bash
pip install mysql-connector-python requests python-dotenv PyPDF2 python-docx pandas scikit-learn
```

### 3. Configure Environment Variables
Create a `.env` file in the project root (excluded from Git via `.gitignore`):

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=resume_reader

GEMINI_API_KEY=your_gemini_api_key_here
MAIL_SENDER=your_sender_email@example.com

TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_CHAT_ID=your_telegram_chat_id
```

> **Note:** `connection.php` automatically loads `.env` variables for PHP scripts, and the Python scripts load `.env` using `python-dotenv`.

### 4. Retrain the Gender Model (Optional)
Pre-trained `gender_model.pkl` and `gender_vectorizer.pkl` files are included. To retrain them from the included CSV datasets:
```bash
python train_gender_model.py
```

### 5. Run Locally
1. Place the project folder inside your web server's document root (e.g., `htdocs/Resume-Reader`).
2. Ensure MySQL is running with the `resume_reader` database configured.
3. Open `http://localhost/Resume-Reader/login.html` (or `dashboard.php`) in your browser.
