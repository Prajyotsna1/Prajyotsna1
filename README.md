<!-- DESIGN 5 · EDITORIAL — pastel, a header sky that follows the time of day, project stories with real numbers -->
<!-- Copy ./assets and ./.github into your Prajyotsna1/Prajyotsna1 repo with this README, then run the "Update sky header" workflow once. -->

<a href="#a-day-of-skies"><img src="https://raw.githubusercontent.com/Prajyotsna1/Prajyotsna1/sky/hero-now.svg" width="100%" alt="Prajyotsna T, under the sky from my portfolio that matches the current time in India, with that time shown" /></a>

I build Android and web apps, and the machine-learning models behind them. Most of my work is about keeping people safe: catching scam calls as they happen, and helping students ask for support sooner.

[LinkedIn](https://www.linkedin.com/in/prajyotsna-thiyassheri-72065528a/) · [Email](mailto:prajyotsna01@gmail.com) · [All repositories](https://github.com/Prajyotsna1?tab=repositories)

## Scam-call protection

### [CyberSentinel](https://github.com/Prajyotsna1/CyberSentinal)

What if your phone could hear a scam before you fall for it? CyberSentinel listens to a live call and runs my own scam classifier on every line, right on the phone. When a caller asks for an OTP or starts a digital-arrest script, it raises a full-screen alarm with a **Cut Call** button.

I trained the classifier in Python on 7 scam types in English, Hindi, Hinglish and Marathi, including 82 lines quoted from 13 Indian news reports. Then I rebuilt its features in Kotlin and tested that both versions give the same answer.

<img src="assets/cybersentinel-eval.svg" width="100%" alt="CyberSentinel: 21 of 21 held-out calls given the right scam type, 40 of 45 single lines, 0 of 30 ordinary calls raised a false alert" />

[Explore the code](https://github.com/Prajyotsna1/CyberSentinal) · [Read the training notes](https://github.com/Prajyotsna1/CyberSentinal/tree/dec_month/ml) · [See the detection engine](https://github.com/Prajyotsna1/CyberSentinal/tree/dec_month/app/src/main/java/com/example/scamcallmonitor/detection)

`Kotlin` `Jetpack Compose` `Firebase` `Gemini API` `Python` `scikit-learn`

## Web apps

### [MindfulConnect](https://github.com/Prajyotsna1/MindfulConnect)

Students rarely book a counsellor on their first bad day. MindfulConnect starts with a short DASS-21 check-in, saves the scores, and lets students book a session with a counsellor, with email updates along the way. A Gemini chatbot is there for the moments in between.

<img src="assets/mindfulconnect-dass21.svg" width="100%" alt="MindfulConnect: the DASS-21 check-in asks 21 questions, 7 each for depression, anxiety and stress" />

[Explore the code](https://github.com/Prajyotsna1/MindfulConnect) · [See the check-in API](https://github.com/Prajyotsna1/MindfulConnect/blob/HEAD/backend/routes/dass21.js) · [See the chatbot route](https://github.com/Prajyotsna1/MindfulConnect/blob/HEAD/backend/routes/chatbot.js)

`MongoDB` `Express` `React` `Node.js` `JWT` `Gemini API`

### [ColorAnaly](https://github.com/Prajyotsna1/ColorAnaly)

Korean colour analysis usually means a paid, in-person session. ColorAnaly does it from one photo. MediaPipe finds your face in the browser, the app samples your skin and corrects for lighting, then sorts it into one of 8 undertone types with a palette to match.

<img src="assets/coloranaly-undertones.svg" width="100%" alt="ColorAnaly sorts skin into 8 undertone types: warm, neutral-warm, neutral, neutral-cool, cool, olive, warm olive and cool olive" />

**[Try it live as ChromaSense](https://chromasense.netlify.app/)** · [Explore the code](https://github.com/Prajyotsna1/ColorAnaly) · [See how undertones are classified](https://github.com/Prajyotsna1/ColorAnaly/blob/HEAD/src/utils/undertoneClassifier.js)

`React` `Vite` `MediaPipe` `Framer Motion`

[ai-survey-generator](https://github.com/Prajyotsna1/ai-survey-generator) turns a topic into a ready-to-use survey, built with Flask and the Gemini API.

## A day of skies

My portfolio paints a different pixel sky for every part of the day, and so does the header above. It follows India time and shows the clock there, updated every five minutes. Come back tonight and it will look different.

<img src="assets/sky/day-strip.svg" width="100%" alt="The eight skies from my portfolio: late night from midnight, pre-dawn from 03:30, dawn from 05:30, morning from 07:00, day from 10:00, sunset from 16:00, twilight from 18:30 and night from 20:00" />

## Skills

<img src="assets/skills.svg" width="100%" alt="Skills. Mobile: Kotlin, Jetpack Compose, Android, Firebase. Web: MERN (MongoDB, Express, React, Node.js), Frappe, Tailwind CSS, Bootstrap, Vanilla JS, HTML, CSS, Flask. AI and data: Python, scikit-learn, pandas, NumPy, Gemini API, MediaPipe. Also: Java, C++, Git." />

## On GitHub

<p>
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=Prajyotsna1&show_icons=true&rank_icon=github&hide_border=true&bg_color=f2edfb&title_color=6c4ab6&text_color=3d3554&icon_color=9b7fd4" alt="GitHub stats" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Prajyotsna1&layout=compact&hide=c%2B%2B,c,cuda,metal,glsl,wgsl,cmake,objective-c&hide_border=true&bg_color=f2edfb&title_color=6c4ab6&text_color=3d3554" alt="Top languages" />
  <img height="160" src="https://streak-stats.demolab.com?user=Prajyotsna1&hide_current_streak=true&card_width=330&hide_border=true&background=f2edfb&sideNums=3d3554&sideLabels=6c4ab6&dates=8a7fa8&stroke=ddd3f0" alt="Total contributions and longest streak" />
</p>

<!--
## Hackathons

- **First place** · Hackathon name, City
- **Finalist** · Hackathon name, Year

**Role** · Club or society name
-->
