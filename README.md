# LogicLens – AI-Powered Code Review Assistant

### See the bug. Understand the logic.

LogicLens is an AI-powered code review assistant designed to help beginner programmers identify, understand, and learn from mistakes in their code. Instead of simply providing corrected code, LogicLens explains potential issues in simple language and guides users towards solving them independently.

The project uses **Python, Streamlit, Ollama, and Llama 3.2 (3B)** to provide locally powered, prompt-guided code reviews.

---

## 🎯 Problem Statement

Beginners often struggle to understand programming errors. Traditional error messages can be confusing, while many AI coding tools provide complete solutions without explaining the underlying logic.

LogicLens aims to bridge this gap by providing structured, beginner-friendly code reviews that focus on understanding errors and improving problem-solving skills.

## ✨ Key Features

- **Multi-language Support:** Select from Python, C, C++, Java, and JavaScript.
- **AI-Powered Code Review:** Analyse submitted code using the Llama 3.2 3B model.
- **Beginner-Friendly Explanations:** Understand why a particular piece of code may be incorrect.
- **Error Classification:** Distinguishes between confirmed bugs, potential risks, and optional style improvements.
- **Learning-Oriented Feedback:** Provides hints and explanations instead of simply giving the complete corrected program.
- **Structured Review Reports:** Presents feedback in a consistent seven-section format.
- **Local AI Processing:** Uses Ollama to run the model locally without requiring a paid cloud API.
- **Input Validation:** Handles empty code submissions and displays appropriate feedback.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | Interactive web interface |
| Ollama | Local model runtime |
| Llama 3.2 (3B) | AI-powered code analysis |
| Markdown | Structured review output |
| VS Code | Development environment |
| Git & GitHub | Version control |

## 🏗️ How It Works

1. **Select Language:** The user chooses a programming language.
2. **Submit Code:** The user pastes their code into the editor.
3. **Prompt Construction:** The application combines the submitted code with predefined review instructions.
4. **AI Analysis:** Ollama sends the prompt to the locally running Llama 3.2 3B model.
5. **Review Generation:** The model analyses the code and generates structured feedback.
6. **Display Results:** Streamlit displays the review in a readable Markdown format.

## 🧠 Prompt Engineering

Prompt engineering is a core part of LogicLens. The project follows an iterative prompt-development approach involving three versions:

- **V1 – Initial Prompt:** Established the AI's role as a code reviewer and defined the basic review instructions.
- **V2 – Prompt Refinement:** Improved instructions and constraints to distinguish confirmed bugs, potential risks, and style suggestions.
- **V3 – Enhanced Prompt:** Introduced few-shot examples and a structured seven-section response format to improve consistency and beginner-friendly explanations.

### V3 Response Structure

The final review format contains seven sections:

1. Overall Code Status
2. Confirmed Bugs
3. Potential Risks
4. Optional Style Improvements
5. Correctness Check
6. Learning Concepts
7. Final Feedback

The prompts also include guardrails to reduce false positives, avoid inventing errors, and encourage learning through hints rather than complete solutions.

## 🖥️ Application Architecture

```text
        User
         |
         v
   Streamlit Interface
         |
         v
     Prompt Builder
         |
         v
   Ollama Runtime
         |
         v
    Llama 3.2 (3B)
         |
         v
   Generated Review
         |
         v
   Markdown Output
```

The application uses a local model runtime. The current prototype analyses submitted code through the language model; it does not execute the submitted program.

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Python 3.10 or later
- Ollama
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Yashiverse/LogicLens.git
```

### 2. Navigate to the Project Directory

```bash
cd LogicLens
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Download the Llama Model

```bash
ollama pull llama3.2:3b
```

### 5. Start Ollama

Ensure the Ollama service is running and the model is available locally.

### 6. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## 🧪 Testing and Evaluation

LogicLens was evaluated through selected code-review test cases to examine the quality and consistency of AI-generated feedback.

The testing focused on:

- Syntax errors
- Logical errors
- Runtime errors
- Incorrect and correct code examples
- Potential risks
- Empty code submissions
- Beginner-friendly explanations

Testing also helped identify limitations such as inaccurate line references, occasional false positives, and inconsistent reasoning from smaller language models.

## ⚠️ Current Limitations

- The AI may occasionally misclassify errors or generate false positives.
- Line-number references may not always be accurate.
- The current prototype reviews submitted code but does not execute it.
- Testing has primarily focused on Python examples.
- Model responses may vary depending on the input and local model capabilities.

## 🔮 Future Scope

- Improve error detection and verification.
- Expand testing across all supported programming languages.
- Add code history and review management.
- Introduce line-by-line error highlighting.
- Support additional locally hosted language models.
- Improve the accuracy and consistency of AI-generated feedback.

## 👥 Team – Context Overflow

**Project:** LogicLens – AI-Powered Code Review Assistant

This project was developed as part of the Prompt Engineering course at Bennett University.

---

### 💡 Our Philosophy

**"See the bug. Understand the logic."**

LogicLens is built around one simple idea: programming is not just about fixing errors; it is about understanding why they happen and learning how to avoid them.
