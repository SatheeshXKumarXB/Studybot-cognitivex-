# Studybot-cognitivex-
📚 StudyMate — AI-Powered Academic Assistant

StudyMate is a simple Python-based AI tool that allows students to interact with their study materials (PDFs such as textbooks, lecture notes, and research papers) in a conversational, question-answering format.

Instead of reading through lengthy PDFs, just upload your files and ask questions — StudyMate will answer using the content from your documents, powered by OpenAI's GPT models.

🔧 Features

Upload one or more PDF files

Extract text from PDFs

Ask natural-language questions about your study material

Get direct, contextual answers based on your documents

🚀 Getting Started
1. Clone the repository

   git clone https://github.com/yourusername/studymate.git
cd studymate

3. Install dependencies

Make sure you have Python 3.7+ installed.

Install required libraries:
pip install PyPDF2 openai

3. Set your OpenAI API key

Open the Python file and replace:
openai.api_key = 'your-openai-api-key'
with your actual API key from platform.openai.com
Alternatively, you can use environment variables for better security:
import os
openai.api_key = os.getenv("OPENAI_API_KEY")
Then set the key in your terminal:
export OPENAI_API_KEY=your-key-here

📄 Usage

Run the main script:
python studymate.py

Follow the prompts:

Enter the file paths of your PDFs (comma-separated).
Ask questions in plain English.
Type exit to quit.

🧠 Example
Welcome to StudyMate!
Enter paths to PDF files, separated by commas: notes1.pdf, lecture2.pdf
Extracting text from notes1.pdf...
Extracting text from lecture2.pdf...
Text extraction complete! You can now ask questions about the content.

Ask your question (or type 'exit' to quit): What is the main idea of Chapter 2?
Answer: The main idea of Chapter 2 is...

📌 Limitations

Works best with text-based PDFs (not scanned images).
For large PDFs, performance may be limited.
Currently uses full document context (can be improved using embeddings for large-scale use).

🛠️ Future Improvements

Use vector embeddings for better scalability (e.g., via faiss or ChromaDB)
Add a web UI (e.g., with Streamlit or Flask)
Support scanned documents via OCR (e.g., Tesseract)
Reference page numbers in answers
