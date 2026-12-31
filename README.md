<!-- DESIGN 5 · EDITORIAL — pastel, a header sky, a live India clock, project stories -->
<!-- Copy ./assets and ./.github into your Prajyotsna1/Prajyotsna1 repo with this README, then run the "Update sky header" workflow once. -->

<img src="https://raw.githubusercontent.com/Prajyotsna1/Prajyotsna1/sky/hero-now.svg" width="100%" alt="Prajyotsna T, under a pastel pixel sky from my portfolio" />

<img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Ftimeapi.io%2Fapi%2FTime%2Fcurrent%2Fzone%3FtimeZone%3DAsia%2FKolkata&query=%24.time&label=India&suffix=%20IST&style=flat-square&labelColor=6c4ab6&color=f2edfb" alt="Current time in India" />

I build Android and web apps, and the machine-learning models behind them. Most of my work is about keeping people safe: catching scam calls as they happen, and helping students ask for support sooner.

[LinkedIn](https://www.linkedin.com/in/prajyotsna-thiyassheri-72065528a/) · [Email](mailto:prajyotsna01@gmail.com) · [All repositories](https://github.com/Prajyotsna1?tab=repositories)

## Scam-call protection

### [CyberSentinel](https://github.com/Prajyotsna1/CyberSentinal)

What if your phone could hear a scam before you fall for it? CyberSentinel listens to a live call and runs my own scam classifier on every line, right on the phone. When a caller asks for an OTP or starts a digital-arrest script, it raises a full-screen alarm with a **Cut Call** button.

I trained the classifier in Python on 7 scam types in English, Hindi, Hinglish and Marathi, including 82 lines quoted from 13 Indian news reports. Then I rebuilt its features in Kotlin and tested that both versions give the same answer.

[Explore the code](https://github.com/Prajyotsna1/CyberSentinal) · [Read the training notes](https://github.com/Prajyotsna1/CyberSentinal/tree/dec_month/ml) · [See the detection engine](https://github.com/Prajyotsna1/CyberSentinal/tree/dec_month/app/src/main/java/com/example/scamcallmonitor/detection)

`Kotlin` `Jetpack Compose` `Firebase` `Gemini API` `Python` `scikit-learn`

## Web apps

### [MindfulConnect](https://github.com/Prajyotsna1/MindfulConnect)

Students rarely book a counsellor on their first bad day. MindfulConnect starts with a short DASS-21 check-in, saves the scores, and lets students book a session with a counsellor, with email updates along the way. A Gemini chatbot is there for the moments in between.

[Explore the code](https://github.com/Prajyotsna1/MindfulConnect) · [See the check-in API](https://github.com/Prajyotsna1/MindfulConnect/blob/HEAD/backend/routes/dass21.js) · [See the chatbot route](https://github.com/Prajyotsna1/MindfulConnect/blob/HEAD/backend/routes/chatbot.js)

`MongoDB` `Express` `React` `Node.js` `JWT` `Gemini API`

### [ColorAnaly](https://github.com/Prajyotsna1/ColorAnaly)

Korean colour analysis usually means a paid, in-person session. ColorAnaly does it from one photo. MediaPipe finds your face in the browser, the app samples your skin and corrects for lighting, then sorts it into one of 8 undertone types with a palette to match.

**[Try it live as ChromaSense](https://chromasense.netlify.app/)** · [Explore the code](https://github.com/Prajyotsna1/ColorAnaly) · [See how undertones are classified](https://github.com/Prajyotsna1/ColorAnaly/blob/HEAD/src/utils/undertoneClassifier.js)

`React` `Vite` `MediaPipe` `Framer Motion`

[ai-survey-generator](https://github.com/Prajyotsna1/ai-survey-generator) turns a topic into a ready-to-use survey, built with Flask and the Gemini API.

## Skills

<img src="assets/skills.svg" width="100%" alt="Skills. Mobile: Kotlin, Jetpack Compose, Android, Firebase. Web: MERN (MongoDB, Express, React, Node.js), Frappe, Tailwind CSS, Bootstrap, Vanilla JS, HTML, CSS, Flask. AI and data: Python, scikit-learn, pandas, NumPy, Gemini API, MediaPipe. Also: Java, C++, Git." />

<!--
## Hackathons

- **First place** · Hackathon name, City
- **Finalist** · Hackathon name, Year

**Role** · Club or society name
-->
