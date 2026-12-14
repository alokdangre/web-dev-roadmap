# Developer Roadmaps, Projects, and Open Source

Pick a developer track, learn the fundamentals in order, build a project for a specific audience, and use those skills to make an open-source contribution. Each track links to study resources and live GitHub issue lists.

- [Web development](#web-development)
- [More developer tracks](#more-developer-tracks)
- [How to pick a first contribution](#how-to-pick-a-first-contribution)

## Web development

A beginner-friendly guide to learning web development, building projects you can make your own, and finding your first open-source contribution.

1. [Pick a study path](#1-pick-a-study-path)
2. [Build a project and make it your own](#2-build-a-project-and-make-it-your-own)
3. [Make your first open-source contribution](#3-make-your-first-open-source-contribution)

### 1. Pick a study path

| If you want to... | Follow this path |
| --- | --- |
| **Start from zero** | Learn the command line, Git, HTML, CSS, JavaScript, and DOM manipulation. Build a recipe website, landing page, and calculator as you go. [The Odin Project Foundations](https://www.theodinproject.com/paths/foundations/courses/foundations/) |
| **Focus on frontend** | Learn semantic HTML, CSS layouts and responsive design, JavaScript and the DOM, accessibility, browser APIs and HTTP, then a framework such as React. [Frontend Developer Roadmap](https://roadmap.sh/frontend) |
| **Focus on backend** | Pick a language and runtime. If you know JavaScript, start with Node.js and Express. Learn HTTP and REST, SQL and databases, authentication, testing, and deployment. [Backend Developer Roadmap](https://roadmap.sh/backend) |
| **Learn full-stack JavaScript** | After Foundations, continue through intermediate HTML and CSS, JavaScript, React, relational databases, and Node.js. Build projects that connect a browser interface to a database-backed application. [The Odin Project Full Stack JavaScript](https://www.theodinproject.com/paths/full-stack-javascript) |
| **Explore software engineering more broadly** | Use a broader roadmap to find computer science fundamentals, project resources, and open-source contribution guides. [Software Engineer Roadmap](https://github.com/carlcastanas/Software-Engineer-Roadmap) |

[Awesome Learn to Code](https://github.com/gibbok/awesome-learn-to-code-p24) is an Awesome-style directory covering all three steps in this guide. The [developer-roadmap GitHub repo](https://github.com/nilbuild/developer-roadmap) backs the interactive roadmap.sh site. If you prefer shorter frontend lessons with projects built in, try [Microsoft's Web Dev for Beginners](https://github.com/microsoft/Web-Dev-For-Beginners).

### 2. Build a project and make it your own

Pick a brief that matches what you just learned. Build the smallest working version, then choose a specific audience and add a feature that solves a problem for them.

#### HTML and CSS — Campus club website

Start from a landing page or recipe site. Turn it into a site for a college club with an event schedule, speaker details, and a signup form. Check that the layout works on a phone and that you can use the form with a keyboard. [Landing page brief](https://www.theodinproject.com/lessons/foundations-landing-page) · [Recipe site brief](https://www.theodinproject.com/lessons/foundations-recipes)

#### JavaScript and APIs — Commute weather dashboard

Start from a weather app that looks up a city. Add saved locations for home and college, then build three UI states for loading, no results, and a failed request. You’ll practice fetching data, updating the DOM, and saving preferences in browser storage. [Frontend project briefs](https://roadmap.sh/frontend/projects)

#### React — Equipment reservation app

Start from a shopping cart. Swap the products for cameras, tripods, or other club equipment. Show available stock, let users update quantities, and prevent them from reserving more than the stock. You’ll practice components, shared state, and quantity validation. [Shopping Cart brief](https://www.theodinproject.com/lessons/react-new-shopping-cart)

#### Node.js and databases — Lab equipment checkout API

Start from an inventory app or a to-do API. Store equipment, borrowers, due dates, and available quantities. Support checkout and return, then write a test that confirms checkout fails when stock is zero. You’ll practice REST endpoints, database relationships, and validation. [Inventory Application brief](https://www.theodinproject.com/lessons/node-path-nodejs-inventory-application) · [Backend project briefs](https://roadmap.sh/backend/projects)

#### More project briefs

- [App Ideas](https://github.com/florinpop17/app-ideas) has beginner, intermediate, and advanced briefs with user stories and optional features. Try a Pomodoro timer, a weather app, or a book finder.
- [Frontend Projects](https://roadmap.sh/frontend/projects) includes single-page sites, accessible forms, interactive components, and API-driven apps.
- [Backend Projects](https://roadmap.sh/backend/projects) includes CLI tools, REST APIs, and larger backend systems.

### 3. Make your first open-source contribution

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

## More developer tracks

- **AI and data** — [Generative AI and LLM applications](#generative-ai-and-llm-applications) · [Machine learning](#machine-learning) · [Deep learning and computer vision](#deep-learning-and-computer-vision) · [MLOps](#mlops) · [Data analytics and visualization](#data-analytics-and-visualization) · [Data engineering](#data-engineering)
- **Infrastructure and reliability** — [DevOps and cloud infrastructure](#devops-and-cloud-infrastructure) · [Site reliability and observability](#site-reliability-and-observability)
- **Mobile and game development** — [Mobile development](#mobile-development) · [Game development](#game-development)
- **Security, testing, and systems** — [Defensive cybersecurity](#defensive-cybersecurity) · [Testing and QA automation](#testing-and-qa-automation) · [Systems programming](#systems-programming) · [Embedded systems and IoT](#embedded-systems-and-iot)
- **Web3, accessibility, desktop, and databases** — [Blockchain application development](#blockchain-application-development) · [Accessibility engineering](#accessibility-engineering) · [Desktop application development](#desktop-application-development) · [Databases and SQL](#databases-and-sql) · [Distributed systems](#distributed-systems)

### Generative AI and LLM applications

- **Learn** — Python or JavaScript → model APIs → structured outputs → embeddings and retrieval → evaluation and deployment. [Microsoft Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners) · [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1)
- **Build** — Build a course handbook assistant that cites the passages it used. Add a small evaluation set with answerable and unanswerable questions and report where it fails.
- **Contribute** — [Hugging Face Course](https://github.com/huggingface/course/issues) — verify a notebook or correct a lesson example.

### Machine learning

- **Learn** — Python and pandas → basic statistics → train/validation/test splits → regression and classification → metrics and feature pipelines. [Microsoft ML for Beginners](https://github.com/microsoft/ML-For-Beginners) · [scikit-learn getting started](https://scikit-learn.org/stable/getting_started.html)
- **Build** — Build a bike rental demand predictor. Compare a simple baseline with a model and evaluate both on later dates the model hasn’t seen.
- **Contribute** — [scikit-learn](https://github.com/scikit-learn/scikit-learn/issues) — start with a documentation example or a narrowly scoped test.

### Deep learning and computer vision

- **Learn** — Tensors → training loops → convolutional networks and transfer learning → error analysis → model export. [PyTorch tutorials](https://docs.pytorch.org/tutorials/) · [Practical Deep Learning for Coders](https://course.fast.ai/)
- **Build** — Build a campus recycling image classifier. Add an uncertain prediction state and test it on photos taken under different lighting.
- **Contribute** — [PyTorch Tutorials](https://github.com/pytorch/tutorials/issues) — run a tutorial and look for a reproducible example correction.

### MLOps

- **Learn** — Experiment tracking → reproducible training → model packaging and serving → CI → monitoring. [MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) · [MLflow docs](https://mlflow.org/docs/latest/)
- **Build** — Take your bike demand model and add reproducible training, experiment tracking, a containerized prediction API, and a report comparing input distributions over time.
- **Contribute** — [MLflow](https://github.com/mlflow/mlflow/issues) — verify a tracking example or find a small integration documentation task.

### Data analytics and visualization

- **Learn** — Spreadsheets → SQL → Python with pandas → charts and dashboards → communicating findings. [SQLBolt](https://sqlbolt.com/) · [Microsoft Data Science for Beginners](https://github.com/microsoft/Data-Science-For-Beginners)
- **Build** — Build a transit reliability dashboard. Let viewers compare routes by time of day and document how missing records affect your conclusions.
- **Contribute** — [pandas](https://github.com/pandas-dev/pandas/issues) or [Apache Superset](https://github.com/apache/superset/issues) — verify an example or find a targeted dashboard documentation task.

### Data engineering

- **Learn** — SQL and Python → batch ingestion → data modeling and transformations → orchestration → data quality and streaming basics. [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) · [dbt quickstarts](https://docs.getdbt.com/docs/get-started-dbt)
- **Build** — Build a daily public-data pipeline that loads raw records, creates analytical tables, and tests for missing values or duplicates. Add a backfill for missed days.
- **Contribute** — [Apache Airflow](https://github.com/apache/airflow/issues) or [dbt](https://github.com/dbt-labs/dbt/issues) — look for a small documentation, example, or test issue.

### DevOps and cloud infrastructure

- **Learn** — Linux and networking → Docker → CI/CD → infrastructure as code → cloud deployment → Kubernetes. [Docker Get Started](https://docs.docker.com/learn/) · [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials) · [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
- **Build** — Containerize a web app and database, run tests in GitHub Actions, deploy to a local Kubernetes cluster, and document how you rolled back a failed release.
- **Contribute** — [Kubernetes website](https://github.com/kubernetes/website/issues) or [Docker Docs](https://github.com/docker/docs/issues) — verify a tutorial step or command in a local setup.

### Site reliability and observability

- **Learn** — SLIs and SLOs → metrics, logs, and traces → alerting → incident response and postmortems. [Google’s Site Reliability Workbook](https://sre.google/workbook/table-of-contents/) · [OpenTelemetry Demo](https://opentelemetry.io/docs/demo/)
- **Build** — Instrument a small API, set a latency objective, and simulate a slow dependency locally. Build a dashboard and write a postmortem using the measurements.
- **Contribute** — [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo/issues) — try a docs correction or a small example configuration change.

### Mobile development

- **Learn** — Pick Android, Flutter, or React Native → UI and navigation → local persistence → networking → device testing. [Android Basics with Compose](https://developer.android.com/courses/android-basics-compose/course) · [Flutter learning pathway](https://docs.flutter.dev/learn/pathway) · [React Native introduction](https://reactnative.dev/docs/getting-started)
- **Build** — Build an offline habit tracker. Add weekly progress, accessible controls, and a way to export progress. Test what happens after a restart.
- **Contribute** — [Flutter](https://github.com/flutter/flutter/issues) or [React Native docs](https://github.com/react/react-native-website/issues) — verify a tutorial or reproduce a small example issue.

### Game development

- **Learn** — Scene and input basics → collision and state → UI and audio → level design → playtesting and export. [Godot’s first 2D game](https://docs.godotengine.org/en/stable/getting_started/first_2d_game/index.html)
- **Build** — Build a top-down puzzle game with three original levels. Add remappable keys and a practice mode that teaches the core mechanic.
- **Contribute** — [Godot Docs](https://github.com/godotengine/godot-docs/issues) — verify a tutorial instruction or fix a small scene or code example.

### Defensive cybersecurity

- **Learn** — Networking and operating systems → secure coding → threat modeling → logging and incident triage. [Microsoft Learn cybersecurity fundamentals](https://learn.microsoft.com/en-us/training/modules/describe-basic-cybersecurity-threats-attacks-mitigations/) · [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- **Build** — Build a dashboard that groups synthetic sign-in events and flags unusual patterns. Include readable explanations and tests for false positives.
- **Contribute** — [OWASP Cheat Sheet Series](https://github.com/OWASP/CheatSheetSeries/issues) — verify a defensive recommendation or suggest a narrowly scoped clarification.

### Testing and QA automation

- **Learn** — Test design → unit and integration tests → API checks → browser end-to-end tests → CI and flaky-test diagnosis. [Vitest guide](https://vitest.dev/guide/) · [Playwright introduction](https://playwright.dev/docs/intro)
- **Build** — Create an automated test suite for your equipment reservation app. Cover out-of-stock items, invalid input, and retrying after an API failure. Run it in CI and save failure traces.
- **Contribute** — [Testing Library docs](https://github.com/testing-library/testing-library-docs/issues) or [Playwright](https://github.com/microsoft/playwright/issues) — run a documented example and submit a small verified correction.

### Systems programming

- **Learn** — C or Rust → memory and ownership → operating system primitives → concurrency → profiling. [The Rust Programming Language](https://doc.rust-lang.org/book/) · [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- **Build** — Build a parallel directory indexer. Benchmark it against a single-threaded version and test how it handles unreadable paths and symbolic links.
- **Contribute** — [Rust Book](https://github.com/rust-lang/book/issues) or [uutils coreutils](https://github.com/uutils/coreutils/issues) — verify a chapter example or look for a small utility test.

### Embedded systems and IoT

- **Learn** — C or MicroPython → GPIO and sensors → timers → serial communication → networking and device testing. [Raspberry Pi Pico getting started](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html) · [Zephyr getting started](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)
- **Build** — Build a room temperature logger. Add a threshold alert and buffer readings locally when the network is unavailable.
- **Contribute** — [Zephyr](https://github.com/zephyrproject-rtos/zephyr/issues) — check for a docs or sample task you can verify on a supported board or simulator.

### Blockchain application development

- **Learn** — Wallets and transactions → smart contract basics → local tests → frontend integration → public testnet deployment. [Ethereum developer docs](https://ethereum.org/developers/docs/) · [Solidity by Example](https://docs.soliditylang.org/en/latest/solidity-by-example.html)
- **Build** — Build an event attendance registry on a local chain or public testnet. Test duplicate signups and show pending and confirmed transaction states in the UI.
- **Contribute** — [ethereum.org website](https://github.com/ethereum/ethereum-org-website/issues) — verify a tutorial link, sample, or documentation correction.

### Accessibility engineering

- **Learn** — Semantic HTML → keyboard and focus behavior → accessible names and forms → manual audits → automated checks. [W3C Web Accessibility Tutorials](https://www.w3.org/WAI/tutorials/) · [MDN Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- **Build** — Audit and improve your campus club site. Fix the signup flow, document keyboard checks, and test whether error messages can be understood without color.
- **Contribute** — [The A11Y Project](https://github.com/a11yproject/a11yproject.com/issues) or [MDN Content](https://github.com/mdn/content/issues) — look for a verified accessibility example or documentation fix.

### Desktop application development

- **Learn** — Pick Electron, Tauri, or a native toolkit → window lifecycle and UI → local storage → background tasks → packaging. [Electron tutorial](https://www.electronjs.org/docs/latest/tutorial/tutorial-first-app) · [Tauri start guide](https://v2.tauri.app/start/)
- **Build** — Build a local Markdown notes app with instant search and file export. Test that window state and unsaved drafts survive a restart.
- **Contribute** — [Tauri documentation](https://github.com/tauri-apps/tauri-docs/issues) — verify a setup instruction on your operating system.

### Databases and SQL

- **Learn** — Relational modeling → joins and aggregation → constraints and transactions → indexes → query plans and performance. [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html) · [CMU Introduction to Database Systems](https://15445.courses.cs.cmu.edu/)
- **Build** — Model a library checkout database. Add constraints and test two simultaneous attempts to borrow the last copy. Compare a slow query plan before and after adding an index.
- **Contribute** — [DuckDB documentation](https://github.com/duckdb/duckdb-web/issues) — find and verify a SQL example locally.

### Distributed systems

- **Learn** — Networking and concurrency → RPC → replication → consistency and failure handling → tracing. [MIT Distributed Systems](https://pdos.csail.mit.edu/6.824/) · [Designing Data-Intensive Applications reading resources](https://github.com/ept/ddia-references)
- **Build** — Build a small background job queue with retries and two workers. Stop one worker mid-job and verify that processing resumes without duplicating the visible result.
- **Contribute** — [NATS Go client](https://github.com/nats-io/nats.go/issues) — reproduce a messaging example or correct a narrowly scoped docs issue.

## How to pick a first contribution

1. Read the repository’s contribution guide and get its example, docs, or tests running locally.
2. Open the live issue list and look for `good first issue` or a clearly scoped documentation or test task. Read the latest comments, check the assignees, and look for a linked PR.
3. Follow the project’s instructions for starting work. In your PR, explain the problem, the change, and how you verified it.

If you want a practice PR first, use [First Contributions](https://github.com/firstcontributions/first-contributions). To browse more projects by language, use [Awesome for Beginners](https://github.com/MunGell/awesome-for-beginners) or [Good First Issue](https://goodfirstissue.dev/).
