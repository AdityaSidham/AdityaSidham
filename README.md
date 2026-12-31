<a href="https://adityasidham.site"><img src="assets/banner.jpg" alt="Aditya Sidham, AI engineer and app developer. I build full-stack apps. M.S. in Applied Data Science, USC, December 2026. Behind the text, a ribbon of lights over the portfolio's drawn Los Angeles at sunset." width="100%"></a>

<p align="center">
  <a href="https://adityasidham.site"><img src="https://img.shields.io/badge/site-adityasidham.site-7C93FF?style=for-the-badge&labelColor=0D1424" alt="Website: adityasidham.site"></a>
  <a href="https://adityasidham.site/assets/resume/Aditya_Sidham_Resume.pdf"><img src="https://img.shields.io/badge/resume-PDF-ECE9E1?style=for-the-badge&labelColor=0D1424" alt="Resume (PDF)"></a>
  <a href="https://www.linkedin.com/in/adityasidham/"><img src="https://img.shields.io/badge/LinkedIn-adityasidham-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0D1424" alt="LinkedIn"></a>
  <a href="mailto:sidham@usc.edu"><img src="https://img.shields.io/badge/email-say%20hello-7C93FF?style=for-the-badge&labelColor=0D1424" alt="Email"></a>
  <a href="https://www.strava.com/athletes/186930143"><img src="https://img.shields.io/badge/Strava-training%20log-FC4C02?style=for-the-badge&logo=strava&logoColor=white&labelColor=0D1424" alt="Strava"></a>
</p>

### Hi, I'm Aditya.

I build complete systems around models that look at the real world: the camera or the label photo, the backend that turns it into data, and the app a person actually uses. Then I stay past the demo and fix what breaks when real people use it.

I finished an M.S. in Applied Data Science at USC in December 2026, after a B.Tech in Computer Engineering from DY Patil RAIT and enterprise backend work at LTIMindtree and TCS. I'm looking for **full-time roles in AI, iOS and backend engineering**, and for early-stage teams that need someone to own a problem end to end.

- **Building** [FitandFine](https://github.com/AdityaSidham/FitandFine), a solo iOS nutrition platform: SwiftUI app, FastAPI backend, four AI agents.
- **Published** Indian patent application 202421099595 for [FitForm](https://github.com/AdityaSidham/FitformAPP), as a co-applicant.
- **Off screen** strength training, calisthenics and distance running, most recently a 30K long run.

## Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/AdityaSidham/FitandFine"><img src="assets/fitandfine.jpg" alt="FitandFine: a solo-built iOS nutrition app that reads food labels, drawn as a phone on a stand beside a soup can"></a>
<h3><a href="https://github.com/AdityaSidham/FitandFine">FitandFine</a></h3>
Nutrition tracking that adapts to the person using it. Barcode and label scanning, Apple Health data, and four Gemini agents that read labels, review your week, suggest meals and propose calorie changes you approve. I built all of it.
<br><br>
<b>&lt;500 ms</b> barcode to food card, <b>14</b> fields read from a label, <b>85%+</b> correct in my own testing. In development.
<br><br>
<sub>SwiftUI, SwiftData, HealthKit, FastAPI, PostgreSQL, Redis, Celery, Gemini API, Docker</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/AdityaSidham/FitformAPP"><img src="assets/fitform.jpg" alt="FitForm: a camera coach that counts a rep only when you finish it, drawn as a wooden figure curling a dumbbell beside a rep counter"></a>
<h3><a href="https://github.com/AdityaSidham/FitformAPP">FitForm</a></h3>
A webcam coach that tracks 33 body landmarks, turns them into joint angles, and counts a rep only when it completes the full range. It led to a published patent application.
<br><br>
<b>25 FPS</b> on a laptop CPU, <b>30% fewer</b> false reps across 120 annotated clips
<br><br>
<sub>Python, MediaPipe, OpenCV, Streamlit</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/AdityaSidham/Chat-DB"><img src="assets/chatdb.jpg" alt="Chat-DB: ask MySQL or MongoDB a question in plain English, drawn as a monitor with a bar chart beside a card cabinet"></a>
<h3><a href="https://github.com/AdityaSidham/Chat-DB">Chat-DB</a></h3>
Ask MySQL or MongoDB a question in plain English. It reads the live schema, writes the SQL or aggregation pipeline, shows it and runs it. I led the four-person USC team.
<br><br>
<b>~60%</b> less query-writing time, <b>92%</b> correct on 150 labeled questions
<br><br>
<sub>Python, Streamlit, Gemini API, MySQL, MongoDB</sub>
</td>
<td width="50%" valign="top">
<a href="https://adityasidham.site"><img src="assets/portfolio-fly.webp" alt="The portfolio's homepage as you scroll: a ribbon of lights over Los Angeles at sunset, then the same lights as a food label, an athlete with dumbbells, a database and a week of shifts, and a flight down through USC's campus to a bench with six small working models"></a>
<h3><a href="https://github.com/AdityaSidham/Adi_Portfolio">adityasidham.site</a></h3>
My portfolio. Case studies with demos you can run. On the homepage, about 9,000 lights over Los Angeles turn into each project as you scroll, then the camera drops through a classroom window at USC and lands on a bench with small working models of six projects. The city is generated in the browser with WebGL2, with no 3D files or video. Plain HTML, CSS and JavaScript.
<br><br>
<b>0</b> frameworks, <b>0</b> third-party requests on first view, <b>5.2:1+</b> text contrast
<br><br>
<sub>HTML, CSS, JavaScript, WebGL2, SVG</sub>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
<h3><a href="https://github.com/AdityaSidham/cutline-sql-leakcheck">sql-leakcheck</a></h3>
A CLI that catches training-data SQL that uses information from after prediction time. It flags unsafe joins, windows and aggregates, then reruns the query in DuckDB to show which training examples change.
<br><br>
<b>54 of 60</b> labeled queries decided correctly, <b>6</b> undecided, <b>0</b> wrong.
<br><br>
<sub>Python, DuckDB, sqlglot</sub>
</td>
</tr>
</table>

## Where I've worked

| | Role | What I did |
|---|---|---|
| **USC Ronald Tutor Campus Center**<br><sub>Los Angeles, 2025 to Dec 2026</sub> | Student Supervisor | Built a scheduling portal for **40+** student associates that totals each person's weekly hours as shifts are picked, cutting weekly scheduling from **3 hours to 1** ([case study](https://adityasidham.site/scheduling-portal)). It checks each pick against availability and booked shifts, allowing back-to-back shifts but flagging overlaps, which brought double bookings down from **8 to 2** a week. |
| **LTIMindtree** (now LTM)<br><sub>Mumbai, Sep to Dec 2024</sub> | Junior Software Engineer | Queued elevator fault reports in Amazon SQS from a Python / Flask API, cutting 95th-percentile response time from **800 to 200 ms** in a load test. Keyed DynamoDB writes by event ID so replaying **10,000** messages created no duplicate records, and scaled Kubernetes workers with queue depth to clear a backlog of **20,000** reports in **6 minutes** instead of 18. |
| **Tata Consultancy Services**<br><sub>Navi Mumbai, Jan to May 2024</sub> | Software Development Intern | Built a Java / Spring Boot importer with row-level validation for the Central Plan Scheme Monitoring project, cutting correction time for a 500-record scheme file from **40 to 15 minutes**. Moved each scheme's rules behind a shared Java interface so **4** schemes use one import path, and replaced pairwise ID checks with a hash set, taking duplicate checks on a 10,000-row batch from **12 seconds to 0.2**. |
| **Aces Invensys Technologies**<br><sub>Navi Mumbai, May to Jun 2023</sub> | IoT Intern | Built a Python / MQTT pipeline that turned live beacon signals into positions, accurate to about **±10 cm** in testing. |

| School | Degree | |
|---|---|---|
| **University of Southern California**<br><sub>Los Angeles, 2025 to Dec 2026</sub> | M.S. Applied Data Science | GPA 3.52. Natural language processing, machine learning for data science, data mining. |
| **DY Patil Ramrao Adik Institute of Technology**<br><sub>Navi Mumbai, 2020 to 2024</sub> | B.Tech Computer Engineering, Data Science specialization | GPA 3.68. Computer vision, IoT and robotics projects. |

## Toolbox

<table>
<tr><td><b>AI and vision</b></td><td><img src="https://img.shields.io/badge/Gemini%20API-1B2640?style=flat-square&logo=googlegemini&logoColor=ECE9E1" alt="Gemini API"> <img src="https://img.shields.io/badge/Claude%20API-1B2640?style=flat-square&logo=claude&logoColor=ECE9E1" alt="Claude API"> <img src="https://img.shields.io/badge/Multi--agent%20orchestration-1B2640?style=flat-square" alt="Multi-agent orchestration"> <img src="https://img.shields.io/badge/RAG-1B2640?style=flat-square" alt="RAG"> <img src="https://img.shields.io/badge/MCP-1B2640?style=flat-square" alt="MCP"> <img src="https://img.shields.io/badge/MediaPipe-1B2640?style=flat-square&logo=mediapipe&logoColor=ECE9E1" alt="MediaPipe"> <img src="https://img.shields.io/badge/OpenCV-1B2640?style=flat-square&logo=opencv&logoColor=ECE9E1" alt="OpenCV"> <img src="https://img.shields.io/badge/PyTorch-1B2640?style=flat-square&logo=pytorch&logoColor=ECE9E1" alt="PyTorch"> <img src="https://img.shields.io/badge/TensorFlow-1B2640?style=flat-square&logo=tensorflow&logoColor=ECE9E1" alt="TensorFlow"> <img src="https://img.shields.io/badge/scikit--learn-1B2640?style=flat-square&logo=scikitlearn&logoColor=ECE9E1" alt="scikit-learn"></td></tr>
<tr><td><b>Languages</b></td><td><img src="https://img.shields.io/badge/Python-1B2640?style=flat-square&logo=python&logoColor=ECE9E1" alt="Python"> <img src="https://img.shields.io/badge/Swift-1B2640?style=flat-square&logo=swift&logoColor=ECE9E1" alt="Swift"> <img src="https://img.shields.io/badge/Java-1B2640?style=flat-square&logo=openjdk&logoColor=ECE9E1" alt="Java"> <img src="https://img.shields.io/badge/C%23-1B2640?style=flat-square" alt="C#"> <img src="https://img.shields.io/badge/TypeScript-1B2640?style=flat-square&logo=typescript&logoColor=ECE9E1" alt="TypeScript"> <img src="https://img.shields.io/badge/JavaScript-1B2640?style=flat-square&logo=javascript&logoColor=ECE9E1" alt="JavaScript"> <img src="https://img.shields.io/badge/C%2B%2B-1B2640?style=flat-square&logo=cplusplus&logoColor=ECE9E1" alt="C++"> <img src="https://img.shields.io/badge/SQL-1B2640?style=flat-square" alt="SQL"> <img src="https://img.shields.io/badge/Bash-1B2640?style=flat-square&logo=gnubash&logoColor=ECE9E1" alt="Bash"></td></tr>
<tr><td><b>Apps</b></td><td><img src="https://img.shields.io/badge/SwiftUI-1B2640?style=flat-square&logo=swift&logoColor=ECE9E1" alt="SwiftUI"> <img src="https://img.shields.io/badge/SwiftData-1B2640?style=flat-square&logo=swift&logoColor=ECE9E1" alt="SwiftData"> <img src="https://img.shields.io/badge/HealthKit-1B2640?style=flat-square&logo=apple&logoColor=ECE9E1" alt="HealthKit"> <img src="https://img.shields.io/badge/React-1B2640?style=flat-square&logo=react&logoColor=ECE9E1" alt="React"> <img src="https://img.shields.io/badge/Streamlit-1B2640?style=flat-square&logo=streamlit&logoColor=ECE9E1" alt="Streamlit"></td></tr>
<tr><td><b>Backend</b></td><td><img src="https://img.shields.io/badge/FastAPI-1B2640?style=flat-square&logo=fastapi&logoColor=ECE9E1" alt="FastAPI"> <img src="https://img.shields.io/badge/Spring%20Boot-1B2640?style=flat-square&logo=springboot&logoColor=ECE9E1" alt="Spring Boot"> <img src="https://img.shields.io/badge/ASP.NET-1B2640?style=flat-square&logo=dotnet&logoColor=ECE9E1" alt="ASP.NET"> <img src="https://img.shields.io/badge/Celery-1B2640?style=flat-square&logo=celery&logoColor=ECE9E1" alt="Celery"> <img src="https://img.shields.io/badge/SQLAlchemy-1B2640?style=flat-square&logo=sqlalchemy&logoColor=ECE9E1" alt="SQLAlchemy"> <img src="https://img.shields.io/badge/REST%20and%20microservices-1B2640?style=flat-square" alt="REST and microservices"></td></tr>
<tr><td><b>Data</b></td><td><img src="https://img.shields.io/badge/PostgreSQL-1B2640?style=flat-square&logo=postgresql&logoColor=ECE9E1" alt="PostgreSQL"> <img src="https://img.shields.io/badge/MySQL-1B2640?style=flat-square&logo=mysql&logoColor=ECE9E1" alt="MySQL"> <img src="https://img.shields.io/badge/SQL%20Server-1B2640?style=flat-square" alt="SQL Server"> <img src="https://img.shields.io/badge/MongoDB-1B2640?style=flat-square&logo=mongodb&logoColor=ECE9E1" alt="MongoDB"> <img src="https://img.shields.io/badge/Redis-1B2640?style=flat-square&logo=redis&logoColor=ECE9E1" alt="Redis"> <img src="https://img.shields.io/badge/Pandas-1B2640?style=flat-square&logo=pandas&logoColor=ECE9E1" alt="Pandas"> <img src="https://img.shields.io/badge/NumPy-1B2640?style=flat-square&logo=numpy&logoColor=ECE9E1" alt="NumPy"> <img src="https://img.shields.io/badge/Apache%20Spark-1B2640?style=flat-square&logo=apachespark&logoColor=ECE9E1" alt="Apache Spark"></td></tr>
<tr><td><b>Cloud and DevOps</b></td><td><img src="https://img.shields.io/badge/AWS%3A%20EC2%2C%20S3%2C%20Lambda%2C%20API%20Gateway%2C%20CloudWatch-1B2640?style=flat-square" alt="AWS: EC2, S3, Lambda, API Gateway, CloudWatch"> <img src="https://img.shields.io/badge/Docker-1B2640?style=flat-square&logo=docker&logoColor=ECE9E1" alt="Docker"> <img src="https://img.shields.io/badge/Linux-1B2640?style=flat-square&logo=linux&logoColor=ECE9E1" alt="Linux"> <img src="https://img.shields.io/badge/Git-1B2640?style=flat-square&logo=git&logoColor=ECE9E1" alt="Git"> <img src="https://img.shields.io/badge/GitHub%20Actions-1B2640?style=flat-square&logo=githubactions&logoColor=ECE9E1" alt="GitHub Actions"></td></tr>
<tr><td><b>Hardware</b></td><td><img src="https://img.shields.io/badge/Arduino-1B2640?style=flat-square&logo=arduino&logoColor=ECE9E1" alt="Arduino"> <img src="https://img.shields.io/badge/Raspberry%20Pi-1B2640?style=flat-square&logo=raspberrypi&logoColor=ECE9E1" alt="Raspberry Pi"> <img src="https://img.shields.io/badge/ESP8266-1B2640?style=flat-square&logo=espressif&logoColor=ECE9E1" alt="ESP8266"> <img src="https://img.shields.io/badge/MQTT-1B2640?style=flat-square&logo=mqtt&logoColor=ECE9E1" alt="MQTT"></td></tr>
</table>

## Landmarks

| When | |
|---|---|
| Jan 2025 | **Patent application published.** Co-applicant on Indian patent application 202421099595, *AI Powered Exercise Tracking and Form Correction System*, for FitForm. |
| Jun 2024 | **Google Data Analytics Professional Certificate.** Data preparation, analysis and visualization, on Coursera. |
| 2023 | **CIIA finalist.** Led the four-person SafeSense team to the Creative Ideas & Innovations in Action finals. |
| Jun 2023 | **Harvard Business School Online.** Business Analytics and Sustainable Business Strategy. |
| Sep 2018 | **SP Robotics Maker of the Month** for a servo robotic arm I built and programmed. |

## Where it started

Before the software got serious, I was debugging with a multimeter as often as a terminal.

<table>
<tr>
<td width="33%" valign="top"><a href="https://adityasidham.site/safesense"><img src="assets/safesense.jpg" alt="The SafeSense scale model home on artificial turf, with an LCD on its wall and a toy fire truck beside it"></a><br><b><a href="https://adityasidham.site/safesense">SafeSense</a></b>, 2023<br>An ESP8266 fire and smoke alarm that reaches you over GSM and Wi-Fi when nobody is home.</td>
<td width="33%" valign="top"><a href="https://adityasidham.site/face-and-hand"><img src="assets/facehand.jpg" alt="The live detection window with hand landmarks, a face box and the number five, with lit LEDs in front"></a><br><b><a href="https://adityasidham.site/face-and-hand">Face &amp; Hand Recognition</a></b>, 2021<br>Count raised fingers on camera and light the same number of LEDs through an Arduino.</td>
<td width="33%" valign="top"><a href="https://adityasidham.site/robotic-arm"><img src="assets/roboticarm.jpg" alt="The black servo robotic arm with its base, shoulder, elbow and gripper"></a><br><b><a href="https://adityasidham.site/robotic-arm">Gesture-Controlled Robotic Arm</a></b>, 2018<br>A servo arm, later extended to mirror your hand through a gyroscope.</td>
</tr>
</table>

---

<p align="center">
  <b>Have a hard problem? I'd like to hear it.</b>
  <br>
  <a href="mailto:sidham@usc.edu">sidham@usc.edu</a> &nbsp;|&nbsp; <a href="https://www.linkedin.com/in/adityasidham/">LinkedIn</a> &nbsp;|&nbsp; <a href="https://adityasidham.site">adityasidham.site</a>
  <br><br>
  <sub>Los Angeles, from Mumbai. The city and models are drawn in code, and the photos are real.</sub>
</p>
