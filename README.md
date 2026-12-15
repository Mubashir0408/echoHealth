EchoHealth 🩺
AI-Powered Respiratory Sound Analysis

EchoHealth is a local AI-powered application that analyzes respiratory and environmental audio to identify sound patterns such as coughing, wheezing, breathing, sneezing, and snoring.

It supports both audio-file uploads and live microphone monitoring, providing structured analysis results, session history, and downloadable reports.
✨ Features
- Audio Analysis: Analyze uploaded audio recordings.
- Live Monitoring: Capture and analyze microphone input in real time.
- AI Sound Classification: Uses Google's pretrained YAMNet model to classify 521 audio categories.
- Respiratory Sound Detection: Highlights selected respiratory sound categories using configurable filtering rules.
- Session History: Store and review previous analysis sessions.
- Detailed Reports: View sound scores, detected events, timestamps, and activity summaries.
- JSON Export: Download complete session reports.
- Local Processing: Run model inference locally without sending recordings to external AI services.
- Responsive Interface: Access the application through desktop and mobile browsers.
🛠️ Tech Stack
Category	Technologies
Frontend	React, Vite
Backend	Python, FastAPI
AI / Machine Learning	Google YAMNet, TensorFlow Lite
Audio Processing	NumPy, SciPy, SoundFile
Database	SQLite
Communication	REST API, WebSockets
Testing	Python unittest, JavaScript tests🏗️ Architecture
EchoHealth follows a local audio-processing pipeline:
1. Audio is captured through a microphone or uploaded as a file.
2. Audio is converted into the required mono, 16 kHz format.
3. The pretrained YAMNet model analyzes the audio.
4. Classification scores are processed using configurable thresholds.
5. Detected sound events and session information are stored in SQLite.
6. Results are displayed through the frontend and can be exported as JSON.
🚀 Getting Started
Prerequisites
- Python 3.10–3.12 (64-bit)
- Node.js and npm
- Windows or Linux
- Internet connection for initial dependency and model downloads
