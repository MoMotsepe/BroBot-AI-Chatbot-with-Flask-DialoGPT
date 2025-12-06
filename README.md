# BroBot-AI-Chatbot-with-Flask-DialoGPT
BroBot is a web-based AI chatbot built with Flask and Hugging Face’s DialoGPT-medium model. Users can interact with BroBot through a simple chat interface, where messages are displayed alongside user and bot avatars. BroBot uses AI to generate natural language responses in real-time, providing a fun and interactive chatting experience.
Features:

Web chat interface using HTML, Bootstrap 4, and jQuery

Real-time AI responses powered by DialoGPT-medium

User and bot message bubbles with avatars and timestamps

Easily customizable bot personality and icon

Flask backend handling AI model inference and AJAX requests

Tech Stack:

Frontend: HTML, Bootstrap 4, jQuery

Backend: Python, Flask

AI Model: Hugging Face Transformers (DialoGPT-medium)

Deployment: Runs locally on Flask (can be deployed to Heroku or other cloud platforms)

Getting Started:

Clone the repository

git clone <repository-url>


Install dependencies

pip install flask torch transformers


Run the Flask app

python app.py


Open your browser and go to http://127.0.0.1:5000 to chat with BroBot

Customizations:

Change the bot avatar by updating the <img> tags in the HTML

Modify bot personality by updating prompts or integrating rule-based responses

Future Improvements:

Add persistent chat history

Add user authentication for personalized chat sessions

Enhance AI responses with custom personality prompts
