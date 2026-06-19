# 🎓 College FAQ Chatbot

An AI-powered College FAQ Chatbot built using **Python, NLP, Machine Learning, and Streamlit**. The chatbot helps students get instant answers to common college-related questions such as admissions, courses, hostel facilities, placements, scholarships, and campus services.

This project uses **Natural Language Processing (NLP)** techniques like **tokenization**, **TF-IDF vectorization**, and **cosine similarity** to understand user queries and return the most relevant responses.

---

## 🚀 Features

- 💬 Interactive chat-based user interface
- 🧠 AI-powered FAQ matching
- 🔤 NLP preprocessing using NLTK
- 📊 TF-IDF text vectorization
- 📈 Cosine similarity-based answer retrieval
- 🎯 Confidence-based response handling
- ⌨️ Realistic typing animation
- 📝 Chat history using Streamlit session state
- 📱 Clean and responsive web interface

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| Streamlit | Web application frontend |
| NLTK | Text preprocessing and tokenization |
| Scikit-learn | TF-IDF and cosine similarity |
| JSON | FAQ dataset storage |
| Git & GitHub | Version control and project hosting |

---

## 🏗️ Project Structure

```
CodeAlphaFAQChatbot/
│
├── app.py             # Streamlit frontend
├── chatbot.py         # AI/NLP processing logic
├── faq.json           # College FAQ dataset
├── requirements.txt   # Required Python libraries
├── .gitignore         # Ignored files for Git
└── README.md          # Project documentation
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Vanshh1sharma/CodeAlphaFAQChatbot.git
```

### 2. Navigate to the Project Folder

```bash
cd CodeAlphaFAQChatbot
```

### 3. Create a Virtual Environment

#### Windows
```bash
python -m venv env
env\Scripts\activate
```

#### Linux / macOS
```bash
python3 -m venv env
source env/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Application

Start the Streamlit server:

```bash
streamlit run app.py
```

The application will open in your default browser.

---

## 💬 Example Questions

Try asking:

- Is hostel available?
- What courses does the college offer?
- Where is the college located?
- Are scholarships available?
- Do you provide placement support?
- Is WiFi available on campus?
- What are the attendance requirements?

---

## 🧠 How It Works

1. User enters a question in the chatbot interface.
2. The text is cleaned and processed using NLTK.
3. TF-IDF converts text into numerical vectors.
4. Cosine similarity compares the user query with available FAQs.
5. The most relevant answer is displayed with a typing animation.

---

## 📷 Project Preview

Add screenshots of your chatbot interface here.

Example:

```
/screenshots/chatbot-ui.png
```

---

## 🔮 Future Improvements

- Integrate BERT/Sentence Transformers for better semantic understanding.
- Add voice input and speech responses.
- Connect with a real college database.
- Support multiple languages.
- Deploy the chatbot online.

---

## 👨‍💻 Author

**Vansh Sharma**

B.Tech CSE (AI) Student  
AI Enthusiast | Python Developer | Tech Explorer

GitHub: https://github.com/Vanshh1sharma

---

## ⭐ Show Your Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

### CodeAlpha Artificial Intelligence Internship Project