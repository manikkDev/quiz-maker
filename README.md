### 🧩 **Project Overview**

The **Quiz App** is a Python-based interactive quiz generator that can automatically create, display, and evaluate quizzes.
It supports dynamic question generation (potentially using an API like OpenAI), user input, and environment variable configuration via a `.env` file.

---

### ⚙️ **Features**

* Interactive command-line interface (CLI)
* Auto-generates quiz questions based on text content or topics
* Loads API keys securely using `.env`
* Can be extended to support multiple difficulty levels or topics
* Easy to configure and run locally

---

### 🧰 **Folder Structure**

```
quiz/
│
├── app.py                  # Main entry point
├── quiz_generator.py       # Quiz logic and generation functions
├── utils.py                # Helper functions
├── .env                    # API keys or environment variables (not pushed to GitHub)
├── requirements.txt        # Dependencies list
└── README.md               # Project documentation
```

---

### 🪄 **1️⃣ Installation**

#### **Step 1: Clone the repository**

```bash
git clone https://github.com/khushii-patil/quiz.git
cd quiz
```

#### **Step 2: Create a virtual environment**

```bash
python -m venv venv
```

#### **Step 3: Activate the virtual environment**

* On **Windows**:

  ```bash
  venv\Scripts\activate
  ```
* On **Mac/Linux**:

  ```bash
  source venv/bin/activate
  ```

#### **Step 4: Install dependencies**

```bash
pip install -r requirements.txt
```

---

### 🔑 **2️⃣ Environment Setup**

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_api_key_here
```


---

### 🚀 **3️⃣ Running the App**

Run the main Python script:

```bash
python app.py
```

If the project has a Streamlit or Flask interface, use:

```bash
streamlit run app.py
```

or

```bash
python -m flask run
```

(depending on the project’s structure)

---

### 🧪 **4️⃣ Example Output**

```
Welcome to the AI Quiz Generator!
Enter a topic: Python basics
Generating quiz...
Question 1: What is a Python list comprehension?
A) ...
B) ...
C) ...
D) ...
Your answer: B
Correct ✅
```

---

### 💡 **5️⃣ Customization**

* Edit `quiz_generator.py` to change question templates or difficulty levels.
* Modify `app.py` to integrate UI (Streamlit/Flask) or connect with databases.
* You can add new environment variables like:

  ```env
  QUIZ_LEVEL=easy
  MODEL=gpt-4
  ```

---
