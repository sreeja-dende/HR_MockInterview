# AI Mock HR Interview 🎙️

A voice-driven mock HR interview that runs entirely in the browser. The interviewer speaks each question aloud, you answer by voice or text with your camera on, and you get a scored feedback report at the end.

**▶ Live demo:** https://sreeja-dende.github.io/HR_MockInterview/ (use Chrome and allow camera and microphone access)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Web Speech API](https://img.shields.io/badge/Web_Speech_API-4285F4?style=flat-square&logo=googlechrome&logoColor=white)

## Features

- **Role-based questions** for Software Engineer, Data Scientist, Product Manager, Marketing Specialist and HR Manager
- **4 interview rounds:** Introduction → Technical → Behavioral → Closing, with a 30-minute session timer
- **Talks and listens:** questions are read aloud with the Speech Synthesis API, and answers are captured with Speech Recognition (or typed)
- **Live camera preview** using `getUserMedia`, so it feels like a real video interview
- **Feedback report:** each answer is analysed with rule-based checks and given a score and suggestions, plus an overall rating
- **Feedback history:** past reports are saved in the browser (localStorage) and can be reopened or deleted

## Run locally

```bash
git clone https://github.com/sreeja-dende/HR_MockInterview.git
cd HR_MockInterview
npx serve .        # or any static server
```

Then open the shown URL in Chrome. Speech recognition needs `localhost` or HTTPS, which is why opening the file directly doesn't work.

## Project structure

```
index.html      # Interview room: role picker, chat, camera and voice controls
feedback.html   # Saved feedback collection
script.js       # Interview flow, speech I/O, answer analysis, scoring, storage
style.css       # Styling
avatar.svg      # Interviewer avatar
```

## Part of

The mock interview module of **[HireReady](https://github.com/sreeja-dende/HireReady)**, my placement preparation platform.
