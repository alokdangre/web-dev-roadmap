# Web Development Roadmap

A beginner-friendly guide to learning web development, building projects you can make your own, and finding your first open-source contribution.

1. [Pick a study path](#1-pick-a-study-path)
2. [Build a project and make it your own](#2-build-a-project-and-make-it-your-own)
3. [Make your first open-source contribution](#3-make-your-first-open-source-contribution)

## 1. Pick a study path

| If you want to... | Follow this path |
| --- | --- |
| **Start from zero** | Learn the command line, Git, HTML, CSS, JavaScript, and DOM manipulation. Build a recipe website, landing page, and calculator as you go. [The Odin Project Foundations](https://www.theodinproject.com/paths/foundations/courses/foundations/) |
| **Focus on frontend** | Learn semantic HTML, CSS layouts and responsive design, JavaScript and the DOM, accessibility, browser APIs and HTTP, then a framework such as React. [Frontend Developer Roadmap](https://roadmap.sh/frontend) |
| **Focus on backend** | Pick a language and runtime. If you know JavaScript, start with Node.js and Express. Learn HTTP and REST, SQL and databases, authentication, testing, and deployment. [Backend Developer Roadmap](https://roadmap.sh/backend) |
| **Learn full-stack JavaScript** | After Foundations, continue through intermediate HTML and CSS, JavaScript, React, relational databases, and Node.js. Build projects that connect a browser interface to a database-backed application. [The Odin Project Full Stack JavaScript](https://www.theodinproject.com/paths/full-stack-javascript) |
| **Explore software engineering more broadly** | Use a broader roadmap to find computer science fundamentals, project resources, and open-source contribution guides. [Software Engineer Roadmap](https://github.com/carlcastanas/Software-Engineer-Roadmap) |

[Awesome Learn to Code](https://github.com/gibbok/awesome-learn-to-code-p24) is an Awesome-style directory covering all three steps in this guide. The [developer-roadmap GitHub repo](https://github.com/nilbuild/developer-roadmap) backs the interactive roadmap.sh site. If you prefer shorter frontend lessons with projects built in, try [Microsoft's Web Dev for Beginners](https://github.com/microsoft/Web-Dev-For-Beginners).

## 2. Build a project and make it your own

Pick a brief that matches what you just learned. Build the smallest working version, then choose a specific audience and add a feature that solves a problem for them.

### HTML and CSS — Campus club website

Start from a landing page or recipe site. Turn it into a site for a college club with an event schedule, speaker details, and a signup form. Check that the layout works on a phone and that you can use the form with a keyboard. [Landing page brief](https://www.theodinproject.com/lessons/foundations-landing-page) · [Recipe site brief](https://www.theodinproject.com/lessons/foundations-recipes)

### JavaScript and APIs — Commute weather dashboard

Start from a weather app that looks up a city. Add saved locations for home and college, then build three UI states for loading, no results, and a failed request. You’ll practice fetching data, updating the DOM, and saving preferences in browser storage. [Frontend project briefs](https://roadmap.sh/frontend/projects)

### React — Equipment reservation app

Start from a shopping cart. Swap the products for cameras, tripods, or other club equipment. Show available stock, let users update quantities, and prevent them from reserving more than the stock. You’ll practice components, shared state, and quantity validation. [Shopping Cart brief](https://www.theodinproject.com/lessons/react-new-shopping-cart)

### Node.js and databases — Lab equipment checkout API

Start from an inventory app or a to-do API. Store equipment, borrowers, due dates, and available quantities. Support checkout and return, then write a test that confirms checkout fails when stock is zero. You’ll practice REST endpoints, database relationships, and validation. [Inventory Application brief](https://www.theodinproject.com/lessons/node-path-nodejs-inventory-application) · [Backend project briefs](https://roadmap.sh/backend/projects)

### More project briefs

- [App Ideas](https://github.com/florinpop17/app-ideas) has beginner, intermediate, and advanced briefs with user stories and optional features. Try a Pomodoro timer, a weather app, or a book finder.
- [Frontend Projects](https://roadmap.sh/frontend/projects) includes single-page sites, accessible forms, interactive components, and API-driven apps.
- [Backend Projects](https://roadmap.sh/backend/projects) includes CLI tools, REST APIs, and larger backend systems.

## 3. Make your first open-source contribution

If you’ve never opened a pull request, follow [First Contributions](https://github.com/firstcontributions/first-contributions). It walks you through forking a repo, making a branch, committing a change, and opening a practice PR. Then pick a real repo that uses a skill you’ve practiced.

| If you know... | Where to look | A sensible first task |
| --- | --- | --- |
| **HTML, CSS, or browser JavaScript** | [MDN Content issues](https://github.com/mdn/content/issues) | Verify a broken or inaccurate example in your browser. Look for `good first issue`, `accepting PR`, or `help wanted`. |
| **Frontend UI and DOM events** | [CircuitVerse issues](https://github.com/CircuitVerse/CircuitVerse/issues) | Look for a small UI bug with clear steps to reproduce. A dropdown that fails to close is an example of a manageable scope. |
| **Web documentation** | [Astro Docs issues](https://github.com/withastro/docs/issues) · [First contribution guide](https://contribute.docs.astro.build/first-time/good-first-contributions/) | Correct an outdated code example or follow a maintainer’s request for a documentation change. |
| **JavaScript learning content** | [The Odin Project curriculum issues](https://github.com/TheOdinProject/curriculum/issues) · [freeCodeCamp issues](https://github.com/freeCodeCamp/freeCodeCamp/issues) · [freeCodeCamp contributor guide](https://contribute.freecodecamp.org/) | Start with a lesson you’ve completed. Look for an incorrect instruction or a broken example you can reproduce. |
| **Node.js, HTTP, or Express** | [Node.js Learn issues](https://github.com/nodejs/learn/issues) · [Express documentation issues](https://github.com/expressjs/expressjs.com/issues) | Run and correct a short example locally, or work on a narrowly scoped documentation change. |
| **SVGs and design assets** | [Simple Icons contribution page](https://github.com/simple-icons/simple-icons/contribute) | Find an icon request or update and follow the repository’s SVG and brand guidelines. |

**Browse more repositories by language:** [Awesome for Beginners](https://github.com/MunGell/awesome-for-beginners) · [Good First Issue](https://goodfirstissue.dev/) · [How to Contribute to Open Source](https://github.com/freeCodeCamp/how-to-contribute-to-open-source)

Before you start, read the repository’s contribution guide. Check recent comments, assignees, and linked pull requests to see if someone is already working on the issue. Choose one change you can explain, reproduce, and verify. The links above point to live issue lists so you can see what’s available when you’re ready.
