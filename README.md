# Cloud Learning Hub

Study notes, practice tests and revision guides for people starting out in cloud
engineering. Everything here was written while working through real training
programmes, and it's shared so new graduates can learn from it too.

> **Start here:** if you're new, read [How to open the notes](#how-to-open-the-notes)
> first. The notes are HTML files, so they open in your web browser, not on GitHub.

---

## What's in this repository

| Folder | What it covers | Status |
|---|---|---|
| [`cloud-associate-engineer/`](cloud-associate-engineer/) | The Cloud Associate Engineer programme: AWS, Terraform, Git and IAM, week by week | Weeks 1 to 3 |

More folders will be added over time (see [What's coming next](#whats-coming-next)).

### Repository layout

```
cloud-learning-hub/
├── README.md
└── cloud-associate-engineer/
    ├── week-01/
    ├── week-02/
    └── week-03/
```

### Cloud Associate Engineer

| Week | Topic | What you'll find |
|---|---|---|
| [Week 1](cloud-associate-engineer/week-01/) | Tooling and foundations | Daily guides for Days 1 to 5, practice tests and a Week 1 architecture diagram |
| [Week 2](cloud-associate-engineer/week-02/) | IAM, security and Terraform state | Daily guides, plus a line-by-line guide to reading a Terraform plan |
| [Week 3](cloud-associate-engineer/week-03/) | Networking | Daily guides |

Each daily guide follows the same structure:

- **Today's mission:** the objective, why it matters, the time it takes and the cost
- **Study notes:** each concept explained in nine steps, with a real-life analogy
- **Hands-on steps:** the commands and code to run, with what you should expect to see
- **Skill Builder and reading:** AWS courses and documentation worth your time
- **Cost check:** what each resource costs and how to clean it up
- **Daily documentation:** a template for your own README notes
- **End of day:** a checklist to confirm you've finished

---

## How to open the notes

The notes are **HTML files**, which are web pages. GitHub shows them as code, so you
need to download them and open them in your web browser (Chrome, Edge, Firefox or Safari).

### Option 1: download one file

1. Open the folder you want, for example `cloud-associate-engineer/week-01/`.
2. Click the file you want, for example `week-01-day-01.html`.
3. Click the **Download raw file** button (the downward arrow icon, top right of the file).
4. Save it somewhere easy to find, such as a `Cloud notes` folder in your Documents.
5. Find the file and **double-click it**. It opens in your default browser.

> **If the file opens as text or saves as `.txt`:** make sure the file name ends in
> `.html`. If it doesn't, rename it so it does, then double-click it again.

### Option 2: download everything at once (recommended)

1. On the main page of this repository, click the green **Code** button.
2. Click **Download ZIP**.
3. Unzip the file:
   - **Windows:** right-click the ZIP file and choose **Extract All**.
   - **Mac:** double-click the ZIP file.
4. Open the extracted `cloud-learning-hub` folder, go into any week's folder, and
   **double-click** an `.html` file.

### Option 3: clone with Git (if you already use Git)

```bash
git clone <repository-url>
cd cloud-learning-hub
```

Then open any `.html` file from your file explorer. Run `git pull` from time to time to
get new notes as they're added.

### If double-clicking doesn't open your browser

- **Windows:** right-click the file, choose **Open with**, then pick your browser.
- **Mac:** right-click the file, choose **Open With**, then pick your browser.
- **Any computer:** open your browser and drag the file into it.

---

## Using the notes

- **Dark mode:** click the **Dark mode** button in the top-right corner. Your browser
  remembers your choice next time.
- **Contents:** use the menu on the left of each guide to jump to any section. On a phone,
  the contents appear at the top.
- **Click to reveal:** questions in "Check your understanding" sections open when you click them.
  Try answering first.
- **Practice tests:** choose **Exam mode** (timed, no feedback until the end) or **Study mode**
  (answers explained straight away). Your best score is saved in your browser.
- **Code blocks:** copy commands straight from the guides. Anything in angle brackets, such as
  `<your-profile-name>`, is a placeholder: replace it with your own value and leave out the brackets.
- **Internet connection:** the notes work offline, but code colouring and maths formatting load
  from the internet, so they look best when you're online.

### Tips for getting the most out of them

- Read the study notes **before** doing the hands-on steps.
- Write down your **predictions** before running commands. Getting one wrong is where most of
  the learning happens.
- Keep your own notes in your own repository, using the daily documentation templates.
- Never paste your real AWS account ID, access keys or passwords into notes, screenshots or
  pull requests.

---

## What's coming next

New folders will be added as more notes are written. The planned layout looks like this:

```
cloud-learning-hub/
├── cloud-associate-engineer/
│   ├── week-01/
│   ├── week-02/
│   └── week-03/
├── cloud-certifications/
│   └── aws-cloud-practitioner/
└── ai-engineer/
```

- **`cloud-certifications/`:** notes for certification courses, starting with
  AWS Certified Cloud Practitioner (service maps and practice tests for each module).
- **`ai-engineer/`:** study notes for AI engineering.

---

## A note on accuracy

These notes were written with the help of an AI assistant (Claude) and checked while the
author worked through each course. Cloud services change often: prices, service names,
Free Tier offers and support plans in particular. Always check the official
[AWS documentation](https://docs.aws.amazon.com/) before relying on a detail, especially
before an exam or a real deployment.

All account IDs, bucket names and personal details in the examples are placeholders.

## Suggestions and corrections

Found a mistake or have an idea? Open an **issue** in this repository, or message the
repository owner. Pull requests with corrections are welcome.