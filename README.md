# Intelligent Sensing Lab Website

> **Coursework:** final project for CS2204 (Web Programming) at City University of Hong Kong. The lab is fictional. The brief came from the course; the HTML, CSS and JavaScript are my own work.

A responsive, multi-page website for a fictional research lab. It presents the lab's research divisions, lets students apply for internships by ranking divisions, and gives visitor information.

**Live demo:** https://AmmarInamullah.github.io/intelligent-sensing-lab/

**Built with:** HTML5, CSS3 and vanilla JavaScript (ES6). No frameworks.

![Home page](screenshots/home.PNG)

## What each page does

| Page | What it shows | JavaScript |
| --- | --- | --- |
| Home (`index.html`) | Lab introduction and research areas | — |
| About | History, divisions and facilities table | — |
| Apply | Internship application: click a division to open it, then rank your choices | Expanding division panels; rank buttons update a "your choices" table live; checks the choices before submitting; clear/reset |
| Information | Lab news and a video section | Rotating promotion banner; video that switches source on a timer |
| Visit | Visitor booking form | Form validation with inline messages; reset handling |
| Contact | Contact details table | — |

The Apply page also has a print stylesheet (`css/printApply.css`), so printing it gives a clean copy of the application.

## Project structure

```
index.html  about.html  apply.html  information.html  visit.html  contact.html  design.html
css/          one stylesheet per page, plus common.css
javascript/   apply.js, information.js, visit.js
image/        logos and division images
screenshots/  images used in this README
```

The videos on the Information page and a helper script used on the Apply and Visit pages are hosted by the CS2204 course website (`personal.cs.cityu.edu.hk`), as the assignment required.

## Run it locally

```bash
git clone https://github.com/AmmarInamullah/intelligent-sensing-lab.git
cd intelligent-sensing-lab
python -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly in a browser also works, but a local server behaves more like the live site.

## Screenshots

| About | Apply |
| --- | --- |
| ![About page](screenshots/about.PNG) | ![Apply page](screenshots/apply.PNG) |

| Information | Visit |
| --- | --- |
| ![Information page](screenshots/information.PNG) | ![Visit page](screenshots/visit.PNG) |

| Contact |
| --- |
| ![Contact page](screenshots/Contact.PNG) |

## What I learned

- Laying out several pages with shared CSS and keeping navigation consistent
- Updating the page with JavaScript in response to clicks (the ranking table)
- Checking form input in the browser and showing clear messages
- Writing a print stylesheet

## Known limitations

- The forms are front-end only. Nothing is sent to a server.
- The videos and helper script depend on the course website staying online.
