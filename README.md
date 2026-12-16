# AI-Powered Interview Guidance System

## Project Description
The AI-Powered Interview Guidance System is a web-based application designed to help students practice interview skills. It generates technical interview questions, captures answers through voice input, and evaluates responses based on communication, fluency, confidence, and relevance.

The application provides individual answer evaluations and an overall performance report with strengths and areas for improvement.

## Features
- **AI-Generated Questions:** Generates technical interview questions using OpenAI API.
- **Speech-to-Text:** Converts spoken answers into text using Speech Recognition.
- **Text-to-Speech:** Reads interview questions and feedback aloud.
- **Answer Evaluation:** Evaluates answers based on communication, fluency, confidence, and relevance.
- **Individual Feedback:** Provides scores for each interview answer.
- **Overall Performance Analysis:** Generates average scores, strengths, and improvement suggestions.
- **Voice-Based Interaction:** Allows users to answer interview questions using a microphone.

## Technologies Used
- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Python, Flask
- **AI Integration:** OpenAI API (GPT-4.1)
- **Speech Recognition:** SpeechRecognition
- **Text-to-Speech:** pyttsx3
- **API Communication:** Flask-CORS, JSON

## Project Structure
```text
AI-Interview-Guidance-System/
│
├── app.py
├── index.html
├── requirements.txt
└── README.md
```

## Application Workflow
1. User starts the interview.
2. AI generates a technical interview question.
3. The question is read aloud using text-to-speech.
4. User answers the question through voice input.
5. Speech recognition converts the answer into text.
6. The answer is evaluated based on different parameters.
7. Individual feedback and scores are displayed.
8. Overall interview performance is analyzed.

## Evaluation Parameters
- Communication
- Fluency
- Confidence
- Relevance

## Installation and Setup

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory:
   ```bash
   cd AI-Interview-Guidance-System
   ```

3. Install the required dependencies:
   ```bash
   pip install flask flask-cors openai pyttsx3 SpeechRecognition
   ```

4. Set your OpenAI API key as an environment variable:
   ```bash
   set OPENAI_API_KEY=your_api_key
   ```

5. Run the Flask application:
   ```bash
   python app.py
   ```

6. Open the frontend HTML file in your browser.

## Future Enhancements
- HR Interview Questions
- Interview Timer
- Detailed Performance Dashboard
- Interview History
- Improved Speech and Fluency Analysis
- Personalized Interview Recommendations

## Author
Developed as an academic project to help students improve their interview preparation and communication skills.
