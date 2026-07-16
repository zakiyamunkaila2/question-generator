# 🤖 Question Generator 🚀

Ever wanted to create your own super-powered quiz? This app lets you pick a subject and a topic, and then it finds cool questions for you!

## 🛠️ Quick Start

1.  **Open your terminal** and enter the folder.
2.  **Turn on your Python environment**:
    *   Linux/Mac: `source .venv/bin/activate`
    *   Windows: `.venv\Scripts\activate`
3.  **Install the magic tools** (only the first time):
    ```bash
    pip install fastapi uvicorn requests
    ```
4.  **Launch the app**:
    ```bash
    uvicorn main:app --reload --port 3003
    ```
5.  **Open your browser** and go to: `http://localhost:3003`

## 🎮 How to Play

1.  **Subject**: Type something like "Science" or "History".
2.  **Topic**: Type something specific like "Space" or "Dinosaurs".
3.  **Count**: Pick how many questions you want.
4.  **Click "Generate"** and watch the magic happen! ✨

## 📂 What's inside?
- `main.py`: The "brain" of our app.
- `static/index.html`: The "face" of our app that you see in the browser.

## 📋 Project Overview
This is a Question Generator Web Application built as a capstone 
project for the Telecel She Codes program. It allows students to 
enter a Subject and Topic and instantly receive generated 
practice questions to help them study.

## 🚀 Steps / Approach
1. Created the project structure in PyCharm
2. Built the HTML form with Subject, Topic and Number of Questions fields
3. Styled the page using CSS for a clean, responsive design
4. Created a FastAPI backend in main.py to handle form submissions
5. Connected static files so FastAPI could serve the HTML and CSS
6. Built the build_page() function to dynamically insert results into HTML
7. Created routes for the homepage (GET /) and form submission (POST /generate)
8. Sent requests to the StartoCode AI API to generate questions
9. Parsed the API response and displayed results on the webpage

## 🔮 Future Improvements
- Add the ability to save generated questions to a file
- Add a feature to select difficulty level (Easy, Medium, Hard)
- Allow users to copy questions to clipboard
- Add a timer feature for timed practice sessions
- Make the app available online so anyone can access it

Built with  She Codes❤️ by Startocode.
Developed by: Munkaila Zakiatu | Telecel She Codess