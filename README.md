# Elona Mbalekwa: MSc thesis media

Media accompanying the MSc thesis by Elona Mbalekwa on augmented reality (AR) and virtual reality (VR) for
teaching logarithmic and exponential functions to first-year students at the University of the
Western Cape (UWC).

- **logAR(ithms)** is an AR mobile application (iOS and Android) with guided 3D graphs,
  Create Your Own in AR, laws and properties, quizzes, and **Logi**, an AI tutor.
- **LogX Lab** is a VR application for the Meta Quest 2 and Quest 3, set in a virtual computer
  laboratory, with the Exponent Laws Challenge and the Function Lab.

## Contents

| Folder | What it holds |
|---|---|
| [`logarithms-AR/screenshots`](logarithms-AR/screenshots) | 47 iPhone screenshots of logAR(ithms), in the order a student uses the app, plus 3 screenshots of the earlier (2023) Android version |
| [`logarithms-AR/demo-videos`](logarithms-AR/demo-videos) | Screen recordings of logAR(ithms) |
| [`LogX-Lab-VR/screenshots`](LogX-Lab-VR/screenshots) | 49 screenshots of LogX Lab: the registration page, the central hub (QuizLab), the Exponent Laws Challenge and the Function Lab |
| [`LogX-Lab-VR/demo-videos`](LogX-Lab-VR/demo-videos) | Recordings of LogX Lab |
| [`diagrams`](diagrams) | The diagrams and result charts used in the thesis |
| [`testing`](testing) | Automated test results of both applications and the AI tutor's response times |
| [`code-snapshots`](code-snapshots) | Screenshots of key source code (Appendices C and D of the thesis) |

## Demo videos

- **logAR(ithms):** [logARithms-AR-demo.mp4](logarithms-AR/demo-videos/logARithms-AR-demo.mp4) (6 min 51 s, iPhone screen recording)
- **LogX Lab** (recorded on the Meta Quest 3, in four parts):
  1. [Opening and the Exponent Laws Challenge](LogX-Lab-VR/demo-videos/LogX-Lab-VR-demo-1-opening-and-Exponent-Laws-Challenge.mp4) (5 min 28 s)
  2. [Function Lab: graphs, surfaces and inverses](LogX-Lab-VR/demo-videos/LogX-Lab-VR-demo-2-Function-Lab-graphs-and-surfaces.mp4) (3 min 34 s)
  3. [Function Lab: challenges, part 1](LogX-Lab-VR/demo-videos/LogX-Lab-VR-demo-3-Function-Lab-challenges-1.mp4) (4 min 44 s)
  4. [Function Lab: challenges, part 2](LogX-Lab-VR/demo-videos/LogX-Lab-VR-demo-4-Function-Lab-challenges-2.mp4) (4 min 46 s)

GitHub plays short videos in the browser; for these longer ones, open the file and click
**View raw** (or the download button) to watch it.

## logAR(ithms) (AR)

| | | | |
|---|---|---|---|
| ![Main menu](logarithms-AR/screenshots/04-main-menu.png) | ![Graph placed on a table](logarithms-AR/screenshots/16-graph-placed-on-table.png) | ![Create Your Own](logarithms-AR/screenshots/19-create-your-own-exponential.png) | ![Family surface](logarithms-AR/screenshots/26-family-surface-exponential-1.png) |
| Main Menu | Graph placed on a table | Create Your Own | Family surface |
| ![Ask Logi](logarithms-AR/screenshots/37-ask-logi-answer-exponential.png) | ![Chat with Logi](logarithms-AR/screenshots/40-chat-with-logi-laws-page.png) | ![Laws of exponents](logarithms-AR/screenshots/06-laws-of-exponents.png) | ![Quiz results](logarithms-AR/screenshots/43-quiz-results-exponents.png) |
| Ask Logi (AI tutor) | Chat with Logi | Laws of exponents | Quiz results |

## LogX Lab (VR)

| | | |
|---|---|---|
| ![Central hub](LogX-Lab-VR/screenshots/QuizLab%201%20-%20ahead.png) | ![Law Sorter](LogX-Lab-VR/screenshots/ExponentGame%206b%20-%20Level%201%20Law%20Sorter%20%28table%29.png) | ![Power Builder](LogX-Lab-VR/screenshots/ExponentGame%208b%20-%20Level%202%20Power%20Builder%20%28table%29.png) |
| Central hub | Level 1: Law Sorter | Level 2: Power Builder |
| ![3D graph](LogX-Lab-VR/screenshots/FunctionLab%205a%20-%20exponential%203D%20graph.png) | ![Family surface](LogX-Lab-VR/screenshots/FunctionLab%205b%20-%20exponential%20surface.png) | ![Challenge](LogX-Lab-VR/screenshots/FunctionLab%208c%20-%20challenge%201%20solved%20%283D%29.png) |
| Function Lab: 3D graph | Function Lab: family surface | Function Lab: challenge solved |

The VR screenshots were rendered from the final Unity scenes at the player's eye height.

## Testing

All automated tests passed on the final code: 5 of 5 for LogX Lab and 15 of 15 for
logAR(ithms), including all 9,072 slider combinations of the shared function model.

![Automated test results](testing/automated-test-results.png)

## Privacy

No participant data is included. The applications store only a self-chosen nickname and a
random participant code; questions asked to the AI tutor are not stored.
