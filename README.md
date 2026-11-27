Mohammed Ahmed — Personal Portfolio

A personal portfolio website that introduces me as a Front-End Developer, showcases my skills and projects, and lets visitors contact me directly through a message form.

🔗 Live site: ibn5imi1.github.io/my-portfolio

📑 Table of Contents
Overview
Tech Stack
File Structure
Site Sections
Interactive Features
CSS Class Reference
Running Locally
Deployment
Editing Guide
Repository Access & Contributions
Contact
🧭 Overview
Item	Value
Type	Single-page website with in-page navigation
Language	English (lang="en")
Design	Responsive, with a hamburger menu on small screens
Hosting	GitHub Pages
Form service	Web3Forms (no custom backend)
🛠 Tech Stack
HTML5 — page structure using semantic elements (header, section, article, footer).
CSS3 — styling in css/style.css, layout with Flexbox.
JavaScript — interactivity in main.js.
Font Awesome — icons (local file css/all.min.css).
SweetAlert2 — popup alerts (loaded from CDN).
Web3Forms — receives contact-form submissions and forwards them by email.
📁 File Structure
my-portfolio/
├── index.html            # Main page (all sections)
├── main.js               # Interactivity script
├── css/
│   ├── all.min.css       # Font Awesome
│   └── style.css         # Site styles
├── webfonts/             # Font Awesome icon fonts (required by all.min.css)
└── images/
    ├── Loop-Logo-black.png       # Favicon
    ├── home.jpg                  # Profile photo (Home section)
    ├── expenses_app.png          # Project screenshots ↓
    ├── college.png
    ├── cv-maker.png
    ├── cruds.png
    ├── dashboard.png
    ├── bookStore.png
    ├── cactus.png
    ├── coutriy-inormation.png
    ├── to-do-list.png
    ├── clothing-store.png
    ├── search-image.png
    ├── quiz-app.png
    └── my-news.png
🧩 Site Sections

The page consists of a header, five sections, and a footer. Each section has an id used by the navigation links.

1. Header — header.header
Text logo: ibnshimi.
Navigation menu (ul.nav-menu) with five links: Home, About, Skills, Portfolio, Contact.
The current link carries the active class.
div.hamburger button (three span.bar elements) toggles the menu on mobile.
2. Home — section#home
Left: job title (Front End Developer), name, and a short bio.
Right: profile photo and social links (Facebook, LinkedIn, Instagram, Codewars, GitHub).
3. About — section#about
Left: four animated stat counters:
Stat	Value (data-target)
Happy Clients	8
Projects Done	14
Problem Solving	450
Working Hours	1000
Right: "Unleash Your Creativity" heading and an introduction paragraph.
4. Skills — section#skills
Left: a text summary of my skills with a link to my Codewars profile.
Right: a progress bar for each skill:
Skill	Class	Level
HTML	.html	95
CSS	.css	90
SASS	.sass	80
JavaScript	.js	80
TypeScript	.typeScript	90
ReactJs	.react	70
Vite	.vite	85
BootStrap	.bootStrap	70
Tailwind	.tailwind	70
SQL	.sql	50
Python	.python	30
Git & GitHub	.git	100

The bar width is set in style.css through the skill's class, and the number shown comes from the h5 element. When changing a level, update both.

5. Portfolio — section#portfolio

13 projects, each in an article.project card with a screenshot, links, a description, and tech tags:

#	Project	Description	Tech	Links
1	College Expenses Manager	Windows desktop app for a university college's finances	Electron, Node.js, SQLite, JS	Download · GitHub
2	College Website	Website of the University College of Architecture, Al-Amarah	HTML, CSS, SASS, JS, Vite	Live · GitHub
3	CV Maker	Build and preview a CV live while typing	HTML, CSS, JS	Live · GitHub
4	CRUDS	Create, read, update, delete and search products	HTML, CSS, JS	Live · GitHub
5	Dashboard	Admin dashboard with reusable components	React, CSS	Live · GitHub
6	Book Store	Online bookstore with a product catalog	HTML, CSS, JS	Live · GitHub
7	Cactus Store	Plant shop landing page	HTML, CSS, JS	Live · GitHub
8	Countries Information	Country details from a JSON data source	HTML, CSS, JS, JSON	Live · GitHub
9	To Do List	Add, complete and remove daily tasks	HTML, CSS, JS	Live · GitHub
10	Clothing Store	Fashion storefront with product cards	HTML, CSS, JS	Live · GitHub
11	Search Image	Photo search using a public images API	HTML, CSS, JS, API	Live · GitHub
12	Quiz App	Multiple-choice quiz with questions from an API	HTML, CSS, JS, API	Live · GitHub
13	My News	News website layout styled with Sass	HTML, Sass	Live · GitHub
6. Contact — section#contact

A form that submits to https://api.web3forms.com/submit via POST, with these fields:

Field	name	Type	Required
Service key	access_key	hidden	—
Name	name	text	✅
Email	email	email	❌
Subject	subject	text	❌
Message	message	textarea	✅
7. Footer — footer.footer

Site owner's name and creation date.

⚙️ Interactive Features

Handled by main.js:

Feature	Elements	Description
Mobile menu	.hamburger, .nav-menu	Opens and closes the menu on click
Active link	.nav-link, .active	Highlights the link of the current section
Counters	h5[data-target]	Counts up from 0 to the data-target value
Floating labels	addClass(value) on onkeyup	Keeps the label raised while the field has text
Submit alert	SweetAlert2 (Swal)	Shows a success/error message after sending the form

Note: main.js is loaded before SweetAlert2, so Swal must only be called inside event handlers (e.g. on submit), not at the top level of the script.

🎨 CSS Class Reference
Class	Purpose
.container	Fixed-width wrapper that centers content
.flex	Horizontal Flexbox layout
.flex1	Flexbox layout for a skill row (name – bar – level)
.mtop	Top spacing between sections
.background2	Secondary section background color
.left / .right	The two content columns in a section
.heading, .heading_top, .heading_bottom	Shared section heading (lines + dot + title)
.dots	Three-dot decoration
.line_bar + skill class	Skill bar width
.project, .project-media, .project-links, .project-body, .project-tags	Project card
💻 Running Locally

No installation or build step is needed.

bash
git clone https://github.com/ibn5imi1/my-portfolio.git
cd my-portfolio

Then open index.html in a browser, or use the Live Server extension in VS Code.

🚀 Deployment

The site is deployed with GitHub Pages:

Push changes to the main branch.
In the repository: Settings → Pages → Source: main / root.
The live site updates automatically within a few minutes.
✏️ Editing Guide
Add a new project
Put the project screenshot in images/.
Copy this template inside div.projects:
html
<article class="project">
  <div class="project-media">
    <img src="images/image-name.png" alt="Image description" loading="lazy" />
    <div class="project-links">
      <a href="LIVE-DEMO-URL" target="_blank" rel="noopener"
         aria-label="Live demo: Project Name" title="Live demo">
        <i class="fas fa-globe"></i>
      </a>
      <a href="GITHUB-REPO-URL" target="_blank" rel="noopener"
         aria-label="GitHub repository: Project Name" title="GitHub">
        <i class="fab fa-github"></i>
      </a>
    </div>
  </div>
  <div class="project-body">
    <h4>Project Name</h4>
    <p>Short project description.</p>
    <ul class="project-tags">
      <li>HTML</li>
      <li>CSS</li>
      <li>JS</li>
    </ul>
  </div>
</article>
Add a new skill
Add a row inside div.line_content:
html
<div class="line flex1">
  <p>Skill Name</p>
  <div class="bar">
    <div class="line_bar skill-class"></div>
  </div>
  <h5>75</h5>
</div>
Set the bar width in css/style.css:
css
.line_bar.skill-class { width: 75%; }
Update the stats

Change the data-target value of the h5 element in the About section.

🔒 Repository Access & Contributions

This is a personal portfolio, and only the owner can push to this repository.

Anyone can view or clone the code, but cloning gives read-only access. Running git push from a clone will be rejected by GitHub unless the user has been added as a collaborator.
The main branch is protected: changes cannot be pushed or merged without the owner's approval.
This repository is not accepting pull requests. If you find a bug or have a suggestion, please open an issue or contact me directly.
📬 Contact
GitHub: ibn5imi1
LinkedIn: mohammed-alsudani
Codewars: ibnshimi
Facebook: ibnshimi

© Mohammed Ahmed (ibnshimi). All rights reserved.