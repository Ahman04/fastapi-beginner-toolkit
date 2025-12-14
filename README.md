# fastapi-beginner-toolkit


A beginner-friendly FastAPI project created using Generative AI as part of the Moringa AI Capstone Project.
This toolkit helps new developers quickly set up, run, and understand a simple FastAPI application.

##  Project Objective

Learn FastAPI using GenAI prompts

Build a minimal working API

Document setup and common issues

Demonstrate how AI accelerates learning


## 🛠️ Tech Stack

Python 3.8+

FastAPI

Uvicorn

VS Code

Linux / macOS / Windows

## 📁 Project Structure
fastapi-beginner-toolkit/
│
├── main.py
├── requirements.txt
└── README.md

## ⚙️ Setup Instructions
1️⃣ Clone the Repository
git clone  <git@github.com:Ahman04/fastapi-beginner-toolkit.git>
cd fastapi-beginner-toolkit

2️⃣ Create & Activate Virtual Environment
python3 -m venv venv
source venv/bin/activate

3️⃣ Install Dependencies
pip install -r requirements.txt

▶️ Running the Application
uvicorn main:app --reload


You should see:

Uvicorn running on http://127.0.0.1:8000

## 🌐 API Endpoints
Endpoint	Description
/	Returns a welcome message
/health	API health status
/docs	Interactive API documentation


📄 Example Response
{
  "message": "Hello FastAPI 👋"
}



🧠 Documentation

toolkit.md → Full beginner guide with AI prompt journal

/docs → Auto-generated Swagger UI

🧪 Common Issues

ModuleNotFoundError: Activate virtual environment

uvicorn not found: Run pip install uvicorn

Port in use: Use --port 8001

📚 References

https://fastapi.tiangolo.com

https://github.com/tiangolo/fastapi

StackOverflow & FastAPI community

🏁 Author

Abdirahman
Software Engineering Student – Moringa School

✅ License

This project is for educational purposes.