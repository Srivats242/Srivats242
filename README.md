# Hi, I’m Srivats Pulumati 👋

**Computer Science · University of Pittsburgh · May 2027**<br>
Information Science minor · Software engineering, applied AI and data engineering

I build tools that help people check the answers they get from software. My document assistant shows the source pages for an answer, my digit classifier displays the examples behind its vote, and my earthquake dashboard counts how many records changed on each refresh.

I’ve worked on enterprise software at **U.S. Steel** and **TriState Capital Bank**. In my undergraduate research at Pitt, I used Python and optical character recognition to extract text from Kichwa-language documents.

[LinkedIn](https://www.linkedin.com/in/srivats-pulumati-45766a219/) · [All repositories](https://github.com/Srivats242?tab=repositories) · [Community tools](#community-tools) · [Research and team projects](#research-and-team-projects)

## Featured projects

Open a project name for the code and technical walkthrough. Try all six demos without an account.

| Project | What to look for | Try it |
| --- | --- | --- |
| **[AI Document Q&A Assistant](https://github.com/Srivats242/AI-Document-QA-Assistant)** | Ask “How much does color printing cost?” and check page 2 of the library guide. Upload a scanned PDF to try text recognition. | [Ask a question](https://srivats242.github.io/AI-Document-QA-Assistant/) |
| **[Automated Manga Page Compositor](https://github.com/Srivats242/Automated-Manga-Page-Compositor)** | Choose a layout, move a speech bubble and export a PNG. The multi-page editor uses Next.js, React and TypeScript. | [Open editor](https://srivats242.github.io/Automated-Manga-Page-Compositor/) · [Watch GIF](https://github.com/Srivats242/Automated-Manga-Page-Compositor/blob/main/docs/screenshots/drag.gif) |
| **[QuakeLedger](https://github.com/Srivats242/QuakeLedger)** | Filter a week of USGS earthquakes by magnitude. The Python pipeline updates revised events in PostgreSQL and shows each load in Streamlit. | [Live map](https://quakeledger.onrender.com/) · [Backup](https://srivats242.github.io/QuakeLedger/) |
| **[Retail Data Pipeline & Data Warehouse](https://github.com/Srivats242/Retail-Data-Pipeline-Data-Warehouse-Project)** | The replay test sends 100 sales through Kafka twice. MySQL keeps **100 sales totaling $21,504.52**, with the duplicate deliveries recorded separately. | [Replay sales](https://retail-data-pipeline-data-warehouse.onrender.com/) · [Pages backup](https://srivats242.github.io/Retail-Data-Pipeline-Data-Warehouse-Project/) · [Snapshot](https://github.com/Srivats242/Retail-Data-Pipeline-Data-Warehouse-Project/blob/main/reports/dashboard.png) |
| **[LaunchBoard](https://github.com/Srivats242/LaunchBoard)** | Move a guest task to Done. See how React, FastAPI and SQLite keep signed-in users’ workspaces separate. | [Live board](https://launchboard-2wk7.onrender.com/) · [Guest backup](https://srivats242.github.io/LaunchBoard/) |
| **[InkScope](https://github.com/Srivats242/InkScope)** | Draw a digit and inspect its five closest matches. The classifier recognized **354 of 360** test images in a comparison of three models. | [Draw a digit](https://inkscope-o1ah.onrender.com/) · [Backup](https://srivats242.github.io/InkScope/) |

<details>
<summary>Demo tips and sample files</summary>

- **Document Q&A** downloads about 140 MB of models on the first AI question. The browser demo processes documents locally. The separate server version uses FastAPI, ChromaDB and GroqCloud.
- **Manga Compositor** can open a [sample scene](https://raw.githubusercontent.com/Srivats242/Automated-Manga-Page-Compositor/main/docs/screenshots/night.json). Save it as `night.json` and choose **Load Project**.
- **Render demos** may take about a minute to wake up on Render. The backup links run in your browser. Use fictional data on LaunchBoard because the demo server can reset.

</details>

## Community tools

These ten tools open with editable examples. Change a value, choose **Analyze**, then export the results. Files stay in your browser.

### Machine learning and forecasting

| Code | Question the tool answers | Demo |
| --- | --- | --- |
| [CivicInbox](https://github.com/Srivats242/CivicInbox) | Which neighborhood requests belong with parks, roads or waste services, and which need human review? | [Route messages](https://srivats242.github.io/CivicInbox/) |
| [PantryCast](https://github.com/Srivats242/PantryCast) | Which of three forecasts came closest to recent food pantry attendance? | [Forecast visits](https://srivats242.github.io/PantryCast/) |
| [MeterLens](https://github.com/Srivats242/MeterLens) | Which days show unusual electricity use compared with the previous week? | [Check readings](https://srivats242.github.io/MeterLens/) |

### Data engineering and analysis

| Code | Question the tool answers | Demo |
| --- | --- | --- |
| [HeadwayLab](https://github.com/Srivats242/HeadwayLab) | Why might passengers wait longer for a bus that runs more often? | [Compare routes](https://srivats242.github.io/HeadwayLab/) |
| [GrantTrace](https://github.com/Srivats242/GrantTrace) | Which awards should count when two grant exports overlap or disagree? | [Reconcile grants](https://srivats242.github.io/GrantTrace/) |
| [DirectoryClean](https://github.com/Srivats242/DirectoryClean) | Which community service listings are duplicates or have conflicting phone numbers? | [Check listings](https://srivats242.github.io/DirectoryClean/) |

### Field operations and software engineering

| Code | Question the tool answers | Demo |
| --- | --- | --- |
| [SupplyRelay](https://github.com/Srivats242/SupplyRelay) | How many donations can volunteers deliver along the routes they can serve? | [Plan deliveries](https://srivats242.github.io/SupplyRelay/) |
| [FieldMerge](https://github.com/Srivats242/FieldMerge) | Which offline edits can be combined safely, and where do two people disagree? | [Compare edits](https://srivats242.github.io/FieldMerge/) |
| [ReleasePath](https://github.com/Srivats242/ReleasePath) | Which tasks will push back a software release if they take longer than planned? | [Trace dependencies](https://srivats242.github.io/ReleasePath/) |
| [CaptionCheck](https://github.com/Srivats242/CaptionCheck) | Which subtitles overlap or disappear too quickly to read? | [Review captions](https://srivats242.github.io/CaptionCheck/) |

## Research and team projects

**[Rec Center Health Tracker](https://github.com/Srivats242/Rec-Center-Health-Tracker-Project)** · Pitt team project<br>
[Log workouts, meals and goals](https://rec-center-health-tracker-project.onrender.com/) · [Pages backup](https://srivats242.github.io/Rec-Center-Health-Tracker-Project/). Use fictional entries only. I built the Express gateway, goal submission, validation and centralized error handling. My fork includes integration tests, [API documentation](https://github.com/Srivats242/Rec-Center-Health-Tracker-Project/blob/main/docs/api-errors.md) and a [dashboard screenshot](https://github.com/Srivats242/Rec-Center-Health-Tracker-Project/blob/main/docs/screenshots/dashboard.png).

**[Obesity Rate Prediction](https://github.com/Srivats242/Obesity-Rate-Prediction-Project)** · Machine learning study<br>
I compared regression models across 167 countries. The random forest’s predictions for 2020–2022 differed from observed rates by **2.72 percentage points** on average in absolute terms. [Run a prediction](https://obesity-rate-prediction-project.onrender.com/) · [Pages backup](https://srivats242.github.io/Obesity-Rate-Prediction-Project/) · [View the original plot](https://github.com/Srivats242/Obesity-Rate-Prediction-Project/blob/main/holdout.png).

**[Voices United](https://github.com/nischal-kharel/Advocacy)** · SteelHacks XII<br>
Our team built a Flask and MySQL prototype for finding Pittsburgh protests and coordinating boycotts. I built the interactive map, home navigation and profile page. [Preview the frontend](https://graceful-sunflower-a20bda.netlify.app/). Features that depend on the hackathon server may be unavailable.

## Technical skills

- **Languages** · Python, Java, JavaScript, TypeScript, C#, SQL
- **Web** · React, Next.js, Tailwind CSS, FastAPI, Flask, Node.js, Express, REST APIs
- **Data systems** · PostgreSQL, MySQL, SQLite, Apache Kafka, ChromaDB
- **AI and analytics** · scikit-learn, pandas, NumPy, Sentence Transformers, OCR, Streamlit
- **Tools** · Docker, Git, GitHub Actions, VS Code, Jupyter Notebook
