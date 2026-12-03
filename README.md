# Backend Development — UPES (`CSFS3008P`)

**Student:** Gurjot Singh  
**SAP ID:** `590014773`  
**Program:** B.Tech CSE (Full Stack), Semester 5 — UPES  
**Course:** Backend Development (`CSFS3008P`)  
**Instructor:** Dr. Prateek Raj Gautam  
**GitHub:** [@Gurjot2006](https://github.com/Gurjot2006)

---

## Repository Overview

This repository contains all **Lab Experiments**, **Lab Examination Work**, **Theory Tasks**, and **Course Assignments** for Backend Development (`CSFS3008P`). Every folder includes its own `README.md` with setup instructions, implementation notes, verification outputs (`evidence/`), and UI screenshots (`screenshots/`).

| Section | Contents | Index |
|---|---|---|
| **Lab** | Experiments 00–15 + Lab Exam 01 (HTML5, CSS, JS, AJAX/jQuery, Node/Express/EJS, MongoDB, PostgreSQL, Django) | [`Lab/README.md`](Lab/README.md) |
| **Theory** | Theory Tasks 1–6 & Assignments 1–3 (Node.js, Flask, FastAPI, Sessions/Cookies, Web Storage, SSR, JSONB, Serverless) | [`Theory/README.md`](Theory/README.md) |

---

## Quick Index

### Lab Experiments & Exam ([`Lab/`](Lab/))

| # | Experiment / Project | Tech Stack | Folder |
|---|---|---|---|
| Exp 00 | Git Basics & Git Hands-on | Git, Bash | [`Lab/Exp00-Git-Basics`](Lab/Exp00-Git-Basics/) |
| Exp 01 | All Possible Elements of HTML5 | HTML5, CSS3, JS | [`Lab/Exp01-HTML5-Elements`](Lab/Exp01-HTML5-Elements/) |
| Exp 02 | All Types of Cascading Style Sheets | HTML5, CSS3 | [`Lab/Exp02-CSS-Types`](Lab/Exp02-CSS-Types/) |
| Exp 03 | Responsive Web Page with HTML & CSS | Flexbox, CSS Grid, Media Queries | [`Lab/Exp03-Responsive-HTML-CSS`](Lab/Exp03-Responsive-HTML-CSS/) |
| Exp 04 | Responsive Web Pages (Bootstrap & Tailwind) | Bootstrap 5.3, Tailwind CSS | [`Lab/Exp04-Responsive-Bootstrap`](Lab/Exp04-Responsive-Bootstrap/) |
| Exp 05 | JavaScript Arrays, Objects & Functions | JavaScript, Node.js | [`Lab/Exp05-JS-Arrays-Objects-Functions`](Lab/Exp05-JS-Arrays-Objects-Functions/) |
| Exp 06 | Client-Side Form Validation | HTML5, JavaScript | [`Lab/Exp06-Form-Validation`](Lab/Exp06-Form-Validation/) |
| Exp 07–08 | ES6, DOM Manipulation & Event Handling | ES6+, DOM API | [`Lab/Exp07_08-ES6-DOM-Events`](Lab/Exp07_08-ES6-DOM-Events/) |
| Exp 09–11 | AJAX, XML, JSON, jQuery & Campus Directory | Fetch, XHR, jQuery, Express | [`Lab/Exp09_10_11-AJAX-jQuery-Website`](Lab/Exp09_10_11-AJAX-jQuery-Website/) |
| Exp 12 | Node.js, Express & EJS Templating | Node.js, Express, EJS | [`Lab/Exp12-NodeJS-Express-EJS`](Lab/Exp12-NodeJS-Express-EJS/) |
| Exp 12B | State Management (Sessions & Cookies) | Express, `express-session`, `cookie-parser` | [`Lab/Exp12B-State-Management`](Lab/Exp12B-State-Management/) |
| Exp 13 | MongoDB Installation & CRUD Basics | MongoDB, `mongosh`, Mongoose | [`Lab/Exp13-MongoDB-Installation`](Lab/Exp13-MongoDB-Installation/) |
| Exp 13A | User Registration & Login System | Express, Mongoose, MongoDB | [`Lab/Exp13A-MongoDB-Mongoose-UserAuth`](Lab/Exp13A-MongoDB-Mongoose-UserAuth/) |
| Exp 13B | User Auth & ToDo REST API | Express, MongoDB, JWT, bcrypt | [`Lab/Exp13B-Express-MongoDB-Todo`](Lab/Exp13B-Express-MongoDB-Todo/) |
| Exp 14 | PostgreSQL: Relational vs Document DBs | PostgreSQL, Docker, MongoDB | [`Lab/Exp14-PostgreSQL`](Lab/Exp14-PostgreSQL/) |
| Exp 15 | Django To-Do Application (v1 & v2) | Python, Django, SQLite | [`Lab/Exp15-Django-Todo-App`](Lab/Exp15-Django-Todo-App/) |
| Exam 01 | Lab Exam 01 — My Notes App | Node.js, Express, EJS, MongoDB | [`Lab/Exam01-Notes-App`](Lab/Exam01-Notes-App/) |

---

### Theory Tasks & Assignments ([`Theory/`](Theory/))

| Item | Topic | Tech Stack | Folder |
|---|---|---|---|
| Task 1 | Node.js, npm, Express & EJS | Node.js, Express, EJS | [`Theory/Task1`](Theory/Task1/) |
| Task 2 | Flask API & Inspecting HTTP Requests | Python, Flask, Postman, `curl` | [`Theory/Task2`](Theory/Task2/) |
| Task 3 | RESTful APIs with FastAPI | Python, FastAPI, OpenAPI | [`Theory/Task3`](Theory/Task3/) |
| Task 4 | Sessions, Cookies & Query Strings | Node.js, Express | [`Theory/Task4`](Theory/Task4/) |
| Task 5 | `localStorage`, `sessionStorage` & JSON | HTML5, JavaScript | [`Theory/Task5`](Theory/Task5/) |
| Task 6 | Server-Side Rendering & Templating | Express + EJS, FastAPI + Jinja2 | [`Theory/Task6`](Theory/Task6/) |
| Assignment 1 | Notes App | HTML, CSS, JavaScript | [`Theory/Assignment1-Notes-App`](Theory/Assignment1-Notes-App/) |
| Assignment 2 | PostgreSQL JSONB vs MongoDB | PostgreSQL 17, MongoDB 8.2 | [`Theory/Assignment2-PostgreSQL-JSONB`](Theory/Assignment2-PostgreSQL-JSONB/) |
| Assignment 3 | Event-Driven Serverless (Topic 9) | Slides (PDF/PPTX), Presenter Notes | [`Theory/Assignment3-Event-Driven-Serverless`](Theory/Assignment3-Event-Driven-Serverless/) |

---

## How to Run Projects Locally

### 1. Clone the repository
```bash
git clone https://github.com/Gurjot2006/BackendDevelopmentUPES.git
cd BackendDevelopmentUPES
```

### 2. Static HTML/CSS/JS experiments
Open `index.html` in any browser or serve the folder locally:
```bash
npx serve .
```

### 3. Node.js / Express projects
```bash
cd <experiment-folder>
npm install
npm start
```

### 4. Python (Flask / FastAPI / Django) projects
```bash
cd <experiment-folder>
python -m venv .venv
# On Windows PowerShell: .venv\Scripts\Activate.ps1
# On macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```
Check each folder's `README.md` for the exact run command (e.g., `python main.py`, `uvicorn main:app --reload`, or `python manage.py runserver`) and database prerequisites (MongoDB / PostgreSQL).
