# Final project: Emotion Detector

Final project for the IBM "Build & Deploy AI Applications with Python & Flask" course.
Project name: **Final project** — Emotion Detector.

AI-based web application that detects emotions in text using the IBM Watson NLP library,
packaged as the `EmotionDetection` module and deployed with Flask.

## Project structure

```
emotion-detector/
├── EmotionDetection/
│   ├── __init__.py            # exposes emotion_detector
│   └── emotion_detection.py   # Watson NLP wrapper (Task 2, 3, 7)
├── templates/index.html       # simple UI (Task 6)
├── static/mywebscript.js      # calls /emotionDetector
├── server.py                  # Flask deployment + error handling + static analysis clean
├── test_emotion_detection.py  # unit tests (Task 5)
├── requirements.txt
└── README.md
```

## Run

```bash
pip install -r requirements.txt
python server.py
# open http://localhost:5000
```

## Tests

```bash
python -m unittest test_emotion_detection.py     # or: python3.11 -m unittest
```

## Static analysis

```bash
pylint server.py
```
