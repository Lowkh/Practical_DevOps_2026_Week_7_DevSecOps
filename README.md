# DevSecOps Practical
## Security Scanning with SAST, SCA and DAST using GitHub Actions

Welcome to this guided, self-directed practical on DevSecOps security scanning.

You will build a small Flask calculator and add three automated security checks to its GitHub Actions pipeline. **SAST** examines the source code, **SCA** examines the libraries the project depends on, and **DAST** attacks the running application from the outside. You will read each report, rank the findings, fix them through a pull request and scan again.

You will work on Windows using a web browser. GitHub Actions runs every scan on hosted runners. No local Git, Python, Docker or IDE installation is required for the required activities.

AI use is optional. If you choose to use an AI/LLM tool, evaluate its suggestions, verify results and acknowledge its assistance.

> Educational use
>
> Use your own disposable learning repository and follow the school’s policies. This project deliberately contains weaknesses so that the scanners have something to find, and it uses intentionally outdated libraries. Never deploy it, and never reuse its code in a real application. Scan only your own application: do not point security scanners at any system you do not own or have permission to test. No secret, personal access token, payment details, cloud subscription or self-hosted runner is required by these instructions.

---

## Contents

- [1. Learning Outcomes](#1-learning-outcomes)
- [2. Practical Overview](#2-practical-overview)
- [3. Submission Requirements](#3-submission-requirements)
- [4. Working Safely](#4-working-safely)
- [5. Optional AI Use and Your Responsibilities](#5-optional-ai-use-and-your-responsibilities)
- [Guided Activities](#guided-activities)
- [6. G1 — Prepare Your Repository](#6-g1--prepare-your-repository)
- [7. G2 — Create the Application and Dependencies](#7-g2--create-the-application-and-dependencies)
- [8. G3 — SAST with CodeQL](#8-g3--sast-with-codeql)
- [9. G4 — SCA with pip-audit](#9-g4--sca-with-pip-audit)
- [10. G5 — DAST with OWASP ZAP](#10-g5--dast-with-owasp-zap)
- [11. G6 — Fix the Findings and Scan Again](#11-g6--fix-the-findings-and-scan-again)
- [12. Small Applied Practical Assessment](#12-small-applied-practical-assessment)
- [13. Reflection](#13-reflection)
- [14. AI/LLM Usage Declaration](#14-aillm-usage-declaration)
- [15. Assessment Criteria](#15-assessment-criteria)
- [16. Troubleshooting and Using AI Effectively](#16-troubleshooting-and-using-ai-effectively)
- [17. Final Submission Checklist](#17-final-submission-checklist)
- [18. After Capturing Your Evidence](#18-after-capturing-your-evidence)
- [Official Documentation](#official-documentation)

---

## 1. Learning Outcomes

By the end of this practical, you should be able to:

1. Explain what SAST, SCA and DAST each examine, and why a pipeline needs all three.
2. Add a CodeQL workflow and locate a finding in the repository’s Security tab.
3. Add a dependency audit workflow and read the vulnerable packages, advisories and fix versions it reports.
4. Add an OWASP ZAP baseline scan of a running application and read its alerts.
5. Distinguish a successful scan run from a clean result.
6. Fix findings through a pull request and confirm the result by scanning again.
7. Explain the difference between a report-only scan and a scan that blocks a change.
8. Explain what each tool cannot find and why some findings are accepted or deferred.

If you choose to use AI, you should also be able to:

9. Ask a focused technical question.
10. Evaluate the response for accuracy, suitability and safety.
11. Verify suggestions through documentation and your own scan results.
12. Acknowledge the assistance accurately.

---

## 2. Practical Overview

| Item | Details |
| :--- | :--- |
| Format | Guided self-learning followed by a small applied assessment |
| Student environment | Windows, web browser and Microsoft Word |
| Account | GitHub account permitted by the school |
| Application | A small Flask calculator written in Python 3.xx |
| SAST tool | GitHub CodeQL |
| SCA tool | pip-audit |
| DAST tool | OWASP ZAP baseline scan |
| Execution environment | GitHub-hosted Linux runners |
| Local installation | None required for this route |
| Guided activities | G1–G6 |
| Applied assessment | Parts A and B |
| Optional tool | An AI/LLM tool permitted by the school |
| Submission | One Word document |

The scanners run on GitHub’s runners, not on your computer. You read results in your browser.

### The Three Kinds of Scan

| | SAST | SCA | DAST |
| :--- | :--- | :--- | :--- |
| Full name | Static Application Security Testing | Software Composition Analysis | Dynamic Application Security Testing |
| Examines | The source code you wrote | The libraries your project uses | The running application, over HTTP |
| Needs the app running? | No | No | Yes |
| Tool in this practical | CodeQL | pip-audit | OWASP ZAP baseline |
| Typical findings | Unsafe patterns, such as debug mode left on | Packages with known vulnerabilities | Missing security headers, exposed behaviour |
| Where you read it | The repository’s Security tab | The run summary and a JSON report | The run summary and an HTML report |
| Main limitation | Cannot see runtime configuration or library flaws | Reports only known, published issues | Passive baseline scans do not attack the app |

Each scan sees a different layer of risk. SAST checks what you wrote, SCA checks what you imported and DAST checks what the live application actually does.

### Pipeline Flow

```text
You push a change or open a pull request
                ↓
SAST   → CodeQL reads the source code
SCA    → pip-audit checks the dependency list
DAST   → the app starts and ZAP scans it
                ↓
Reports appear in the Security tab, run summaries and artifacts
                ↓
You read, rank and fix the findings, then scan again
```

### Report-Only and Blocking Scans

In this practical the SCA and DAST scans are **report-only** at first. They report findings without failing the run, so you can learn to read results before enforcing rules. In Assessment Part B you convert the SCA scan into a **gate** that blocks a change.

A green run means that the tool ran successfully. It does not mean the application is free of problems.

### Required Route

```text
Create repository and enable code scanning
                ↓
Add the Flask calculator and its dependency list
                ↓
Add SAST workflow → read the CodeQL finding
                ↓
Add SCA workflow → read the vulnerable packages
                ↓
Add DAST workflow → read the ZAP alerts
                ↓
Fix all three through one pull request → scan again → compare
                ↓
Add a vulnerable dependency → observe it in the report
                ↓
Turn the SCA scan into a gate → fix the dependency → merge
```

Capture evidence as you work, especially the findings before you fix them. Organise it under the relevant Word document headings before continuing.

### Readiness Conditions

You need to be able to sign in to GitHub, create a repository and use GitHub Actions. CodeQL code scanning is free for public repositories; private repositories need additional GitHub security features that depend on the plan.

If the school requires private repositories on a plan without code scanning, or access is blocked, capture the restriction and document the unfinished activity. Do not bypass the school’s policies or enable paid usage.

---

## 3. Submission Requirements

Submit one Word document containing:

1. Your name, student ID, class and learning repository URL.
2. Screenshot evidence under headings G1–G6.
3. Screenshot evidence for assessment Parts A and B.
4. A reflection of approximately 100–150 words.
5. A brief AI/LLM usage declaration stating whether you used AI.

No separate report, source-code upload, ZIP file, scan artifact, video or AI conversation transcript is required. The code and workflow history remain in your learning repository. Downloaded reports support your investigation; they are not separate submission files.

### Prepare Your Document

Use these headings:

```text
DevSecOps Practical

Student Details and Repository URL
G1 — Repository and Code Scanning
G2 — Application and Dependencies
G3 — SAST Finding
G4 — SCA Findings
G5 — DAST Findings
G6 — Fix and Re-scan
Assessment Part A — New Dependency
Assessment Part B — Security Gate
Reflection
AI/LLM Usage Declaration
```

Save using the school’s naming convention. If none is specified, use:

```text
StudentID_DevSecOps_Practical.docx
```

Save your work regularly. Evidence may support more than one heading; reference existing evidence instead of taking an unnecessary duplicate.

### Screenshot Expectations

Each screenshot must include your initials or another identifier that demonstrates the work is your own, alongside the relevant technical work.

- Keep your repository owner/name, the initials-labelled run title or the initials in a run summary visible.
- The calculator page and workflow summaries display your initials. Use them where they are relevant.
- Keep relevant branch names, check names, alert names and package names readable.
- For a downloaded HTML report, arrange the report beside the matching GitHub run summary so that your initials and the report are in the same capture.
- Capture each finding before you fix it.
- Use more than one screenshot if necessary; do not shrink text until it becomes unreadable.
- Do not add identification afterwards using an image editor.
- Do not submit generated, reconstructed or misleadingly edited output.
- Exclude passwords, tokens, full student IDs and unrelated private information from screenshots unless required by the school.

Visible identification supports attribution; it does not replace evidence of the work. Short captions are optional.

---

## 4. Working Safely

- Follow the school’s account, repository, security and AI-use policies.
- Use your own learning repository, not the teaching repository or another student’s repository.
- Use initials rather than full student details in repository content and on the web page.
- The practice code contains deliberate weaknesses and outdated libraries. Do not deploy it, do not expose it to the internet and do not copy it into real projects.
- Scan only your own application, and only inside the supplied workflow. Never point ZAP or any other scanner at a website you do not own or have written permission to test.
- Findings in a public repository can be seen by others. Publish only the supplied demonstration code.
- Check Actions and code-scanning access and account usage limits. Stop if payment details or unauthorised access changes are required.
- Do not create secrets, access tokens or self-hosted runners.
- Keep the workflow permissions as supplied. Do not broaden them.
- Put deliberate changes only in the named practice branch.
- Check the latest scan results before merging; do not bypass existing school rules.
- Preserve runs, pull requests and alerts until evidence is complete and any retention instructions issued by the school have been met.

---

## 5. Optional AI Use and Your Responsibilities

You may complete every required activity using this guide and official documentation without AI. No explanation for not using AI is required.

If you choose to use AI:

```text
Identify a question → ask clearly → evaluate → verify → acknowledge
```

| Responsibility | What to do |
| :--- | :--- |
| Ask clearly | Include the relevant file, workflow step and exact message or finding name. |
| Protect information | Remove credentials, student details and unrelated private content. |
| Evaluate | Compare the response with your actual code, report and scan results. |
| Preserve safeguards | Do not disable a scan, hide a finding or loosen a permission just to obtain a green result. |
| Verify | Consult official documentation and re-run the scan to confirm the effect of a change. |
| Acknowledge | State the tool, purpose and how its advice was checked. |

AI tools can be wrong about library versions and about which findings matter. Check any version number against your own report before using it.

No AI conversation screenshots or transcripts are required.

---

## Guided Activities

Complete G1–G6 in order. All required code is supplied below.

| Activity | Expected Outcome |
| :--- | :--- |
| G1 | Personalised repository with a `main` branch |
| G2 | Flask calculator, page files and a dependency list |
| G3 | CodeQL finding for debug mode in the Security tab |
| G4 | pip-audit report listing vulnerable packages |
| G5 | ZAP baseline report listing alerts |
| G6 | Findings fixed through a pull request and confirmed by scanning again |

### Key Concepts

| Term | Meaning in this practical |
| :--- | :--- |
| SAST | Analysing source code for insecure patterns without running it. |
| SCA | Checking the libraries a project depends on for known vulnerabilities. |
| DAST | Testing the running application from the outside. |
| Transitive dependency | A library that your library depends on, which you did not choose directly. |
| CVE or advisory | A published identifier for a known vulnerability. |
| Fix version | The first library version in which a vulnerability is corrected. |
| Severity | An estimate of how serious a finding is, such as High, Medium or Low. |
| False positive | A finding that is reported but is not a real problem in your context. |
| Passive scan | A scan that observes responses without sending attack traffic. |
| Security header | A response header that tells the browser to apply a protection. |
| Report-only scan | A scan that reports findings without failing the run. |
| Security gate | A check that fails the run when it finds a problem, so the change can be blocked. |
| Workflow, job, step, event | The GitHub Actions concepts used in the earlier practicals. |

### Before You Begin

- [ ] I can sign in and create a learning repository.
- [ ] I can use GitHub Actions and code scanning, or I will record the restriction.
- [ ] I have prepared my Word document.
- [ ] I understand the screenshot identification requirements.
- [ ] I understand that the practice code is deliberately weak and must not be deployed.
- [ ] I understand that AI is optional.

---

## 6. G1 — Prepare Your Repository

### 6.1 Create the Repository

1. Open [GitHub](https://github.com/) and sign in using the account permitted by the school.
2. Select the `+` menu and choose New repository.
3. Name it `security-scan-ab`, replacing `ab` with your initials. If that name already exists, use another suitable name such as `security-scan-ab-lab`.
4. Use the description:

   ```text
   A guided DevSecOps practical using SAST, SCA and DAST with GitHub Actions.
   ```

5. Choose a visibility that the school permits and that supports code scanning on your account.
6. Select the option to add a README and create the repository.
7. Confirm that the default branch is named `main`. If it is not, rename it through the repository’s branch settings if permitted before continuing.

Use a new repository rather than a fork for this route.

### 6.2 Personalise the README

1. Open `README.md` and select the pencil/edit control.
2. Paste the following and replace `AB` with your initials:

```markdown
# Security Scan Practical — AB

Student initials: AB

This repository demonstrates SAST, SCA and DAST scanning with GitHub Actions.

Warning: this project is deliberately weak and uses outdated libraries for learning.
Do not deploy it.
```

3. Select Commit changes.
4. Use the message `Personalise security practical` and commit directly to `main`.

### 6.3 Check the Security Tab

1. Open your repository’s Security tab.
2. Look for Code scanning in the left menu. It may say that no results exist yet.
3. Do not enable any default setup. You will add your own workflow in G3.

### Evidence for G1

Capture the repository home page with the owner/name, `main` branch and personalised README visible. Capture the Security tab. Add the repository URL to your Word document.

### Readiness Checkpoint

Confirm you can create and edit files and open the Security tab. If account, Actions or code-scanning restrictions prevent progress, use Section 16 and record the limitation honestly.

---

## 7. G2 — Create the Application and Dependencies

### 7.1 Create a File in GitHub

For each file below:

1. Open the repository’s Code page and select `main`.
2. Select Add file → Create new file.
3. Enter the exact filename, including any folder.
4. Paste the supplied content without the Markdown fence lines.
5. Select Commit changes and commit directly to `main` with the suggested message.

No workflow exists yet, so these starting commits will not run any scan.

### 7.2 Create `app.py`

```python
from flask import Flask, jsonify, render_template, request

app = Flask(__name__)


@app.route("/")
def index():
    return render_template("index.html")


@app.route("/calculate", methods=["POST"])
def calculate():
    try:
        data = request.get_json()
        num1 = float(data["num1"])
        num2 = float(data["num2"])
        operation = data["operation"]
    except (TypeError, ValueError, KeyError):
        return jsonify({"error": "Invalid input"}), 400

    if operation == "add":
        result = num1 + num2
    elif operation == "subtract":
        result = num1 - num2
    elif operation == "multiply":
        result = num1 * num2
    elif operation == "divide":
        if num2 == 0:
            return jsonify({"error": "Cannot divide by zero"}), 400
        result = num1 / num2
    else:
        return jsonify({"error": "Invalid operation"}), 400

    return jsonify({"result": result})


if __name__ == "__main__":
    # Teaching setting: debug mode and all-interfaces binding are fixed in G6.
    app.run(host="0.0.0.0", port=5000, debug=True)
```

Commit message:

```text
Add Flask calculator
```

### 7.3 Create `templates/index.html`

Replace `AB` with your initials, using 2–4 capital letters.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Simple Calculator</title>
  <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
</head>
<body>
  <main class="calculator">
    <h1>Simple Calculator</h1>
    <p>Student: <strong id="student-initials">AB</strong></p>

    <input type="number" id="num1" placeholder="Enter first number" step="any">
    <input type="number" id="num2" placeholder="Enter second number" step="any">

    <div class="buttons">
      <button type="button" data-operation="add">Add (+)</button>
      <button type="button" data-operation="subtract">Subtract (-)</button>
      <button type="button" data-operation="multiply">Multiply (&times;)</button>
      <button type="button" data-operation="divide">Divide (&divide;)</button>
    </div>

    <div id="result" role="status"></div>
  </main>

  <script src="{{ url_for('static', filename='app.js') }}"></script>
</body>
</html>
```

Commit message:

```text
Add calculator page
```

### 7.4 Create `static/style.css`

```css
body {
  font-family: Arial, sans-serif;
  max-width: 400px;
  margin: 50px auto;
  padding: 20px;
  background-color: #f0f0f0;
}

.calculator {
  background: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

input {
  width: 100%;
  padding: 10px;
  margin: 10px 0;
  border: 1px solid #ddd;
  border-radius: 4px;
  box-sizing: border-box;
}

button {
  width: 48%;
  padding: 10px;
  margin: 5px 1%;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  background-color: #4caf50;
  color: white;
  font-size: 16px;
}

button:hover {
  background-color: #45a049;
}

#result {
  margin-top: 20px;
  padding: 15px;
  background-color: #e8f5e9;
  border-radius: 4px;
  font-size: 20px;
  text-align: center;
}

#result.error {
  background-color: #ffebee;
  color: #c62828;
}
```

Commit message:

```text
Add calculator styles
```

### 7.5 Create `static/app.js`

```javascript
async function calculate(operation) {
  const num1 = document.getElementById("num1").value;
  const num2 = document.getElementById("num2").value;
  const resultDiv = document.getElementById("result");

  if (num1 === "" || num2 === "") {
    resultDiv.className = "error";
    resultDiv.textContent = "Please enter both numbers";
    return;
  }

  try {
    const response = await fetch("/calculate", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        num1: parseFloat(num1),
        num2: parseFloat(num2),
        operation: operation
      })
    });
    const data = await response.json();

    if (response.ok) {
      resultDiv.className = "";
      resultDiv.textContent = "Result: " + data.result;
    } else {
      resultDiv.className = "error";
      resultDiv.textContent = "Error: " + data.error;
    }
  } catch (error) {
    resultDiv.className = "error";
    resultDiv.textContent = "Connection error";
  }
}

document.querySelectorAll("button[data-operation]").forEach(function (button) {
  button.addEventListener("click", function () {
    calculate(button.dataset.operation);
  });
});
```

Commit message:

```text
Add calculator script
```

The styles and script are separate files, not inline in the page. This matters later, when you add a strict Content Security Policy.

### 7.6 Create `requirements.txt`

```text
flask==2.2.2
werkzeug==2.2.2
requests==2.25.1
urllib3==1.26.5
```

Commit message:

```text
Add dependency list
```

These versions are intentionally old so that the SCA scan has something to find. `requests` and `urllib3` are not used by the calculator; they are included only to give the scanner more to report. Never deploy an application with these versions.

### 7.7 Understand the Weaknesses You Have Added

You do not need to fix anything yet. Note these points for later.

| Where | What it is | Which scan should notice it |
| :--- | :--- | :--- |
| `app.run(..., debug=True)` | Debug mode exposes an interactive debugger if an error occurs. | SAST |
| `host="0.0.0.0"` | The development server listens on every network interface. | Review by hand |
| `requirements.txt` | Old pinned versions with published vulnerabilities. | SCA |
| No security headers in responses | The browser is not told to apply protections. | DAST |

### Expected Files

```text
security-scan-ab/
├── README.md
├── app.py
├── requirements.txt
├── static/
│   ├── app.js
│   └── style.css
└── templates/
    └── index.html
```

### Evidence for G2

Capture the file listing and the `app.run` line in `app.py`, keeping repository identification visible. No local execution is required.

---

## 8. G3 — SAST with CodeQL

SAST reads your source code without running it. CodeQL turns the code into a database and runs queries that look for insecure patterns.

### 8.1 Add the SAST Workflow

1. On `main`, select Add file → Create new file.
2. Enter the full filename:

   ```text
   .github/workflows/sast.yml
   ```

3. Paste the workflow below.
4. Replace both occurrences of `AB` with your initials: in `run-name` and `STUDENT_INITIALS`.
5. Preserve spaces and indentation. Do not use tabs or include Markdown fences.
6. Commit directly to `main` with the message `Add CodeQL SAST workflow`.

```yaml
name: SAST - CodeQL
run-name: SAST - AB | ${{ github.event_name }} | ${{ github.ref_name }}

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  actions: read
  contents: read
  security-events: write

env:
  STUDENT_INITIALS: AB

jobs:
  analyze:
    name: CodeQL analysis
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository
        uses: actions/checkout@v6

      - name: Show run identity
        run: |
          echo "Student initials: $STUDENT_INITIALS"
          echo "Repository: $GITHUB_REPOSITORY"
          echo "Event: $GITHUB_EVENT_NAME"
          echo "Commit: $GITHUB_SHA"

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v4
        with:
          languages: python
          queries: security-extended

      - name: Run CodeQL analysis
        uses: github/codeql-action/analyze@v4
        with:
          category: sast
```

### 8.2 Understand the Workflow

| Component | Purpose |
| :--- | :--- |
| `push` and `pull_request` on `main` | Scans each change that reaches or targets `main`. |
| `workflow_dispatch` | Allows a manual run from the Actions page. |
| `security-events: write` | Allows the job to upload results to the Security tab. |
| `actions: read` | Lets the analysis read workflow run information. |
| `languages: python` | Tells CodeQL which language to analyse. |
| `queries: security-extended` | Runs the standard security queries plus extra ones, with more results. |
| `analyze` with `category: sast` | Runs the analysis and uploads the results under the label `sast`. |

CodeQL for Python does not need your dependencies to be installed, so this workflow has no install step.

### 8.3 Run and Read the Result

1. The commit to `main` starts a run. Open Actions and select SAST - CodeQL.
2. Wait for the run to finish. The first run can take a while.
3. Open the Security tab and select Code scanning.
4. Find the alert named `Flask app is run in debug mode`.
5. Open it and read:
   - the rule name and severity;
   - the file and line, which should point to `app.run` in `app.py`;
   - the description of why it is a risk.

The query’s documentation rates this finding at security severity 7.5 and explains that running Flask in debug mode may let an attacker reach the Werkzeug debugger.

### 8.4 Think About the Finding

Answer for yourself:

- Why is debug mode helpful to a developer but dangerous on a reachable server?
- Is this finding a real problem for this practice project? Would it be in production?
- What does CodeQL not tell you about this application?

If you use AI, verify its explanation against the alert description and the query documentation.

### Evidence for G3

Capture the successful SAST run, and the open alert showing its name, severity and the highlighted `app.run` line. Keep repository identification visible.

### First-Result Checkpoint

If no alert appears, check that the run finished, that `app.py` is in the repository root and that you are viewing the `main` branch. Use Section 16 if it still does not appear.

---

## 9. G4 — SCA with pip-audit

SCA checks the libraries your project uses against databases of known vulnerabilities. A single direct dependency can pull in several others, so the report can include libraries you never chose.

### 9.1 Add the Summary Script

Create the file `scripts/summarise_pip_audit.py`. It reads the JSON report and prints a short table in the run summary.

```python
import json
import os
from pathlib import Path

REPORT = Path("pip-audit-report.json")
initials = os.getenv("STUDENT_INITIALS", "NOT-SET")
summary_file = os.getenv("GITHUB_STEP_SUMMARY")

lines = [f"## SCA summary - {initials}", ""]

if not REPORT.exists():
    lines.append("No pip-audit report was produced.")
else:
    data = json.loads(REPORT.read_text(encoding="utf-8"))
    deps = data["dependencies"] if isinstance(data, dict) else data

    rows = []
    for dep in deps:
        for vuln in dep.get("vulns", []):
            rows.append(
                (
                    dep.get("name", "?"),
                    dep.get("version", "?"),
                    vuln.get("id", "?"),
                    ", ".join(vuln.get("aliases", [])) or "-",
                    ", ".join(vuln.get("fix_versions", [])) or "none listed",
                )
            )

    lines.append(f"- Packages checked: {len(deps)}")
    lines.append(f"- Vulnerable packages: {len({row[0] for row in rows})}")
    lines.append(f"- Known vulnerabilities: {len(rows)}")
    lines.append("")

    if rows:
        lines.append("| Package | Version | Advisory | Aliases | Fix versions |")
        lines.append("| --- | --- | --- | --- | --- |")
        for row in rows:
            lines.append("| " + " | ".join(row) + " |")
    else:
        lines.append("No known vulnerabilities were reported.")

text = "\n".join(lines) + "\n"
print(text)

if summary_file:
    with open(summary_file, "a", encoding="utf-8") as handle:
        handle.write(text)
```

Commit message:

```text
Add pip-audit summary script
```

### 9.2 Add the SCA Workflow

Create `.github/workflows/sca.yml`, replace both occurrences of `AB` with your initials and commit to `main` with the message `Add pip-audit SCA workflow`.

```yaml
name: SCA - pip-audit
run-name: SCA - AB | ${{ github.event_name }} | ${{ github.ref_name }}

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

env:
  STUDENT_INITIALS: AB

jobs:
  audit:
    name: Dependency audit
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository
        uses: actions/checkout@v6

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install pip-audit
        run: python -m pip install pip-audit

      - name: Run pip-audit (report only)
        continue-on-error: true
        run: pip-audit -r requirements.txt -f json -o pip-audit-report.json

      - name: Summarise findings
        if: ${{ always() }}
        run: python scripts/summarise_pip_audit.py

      - name: Upload pip-audit report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: pip-audit-report
          path: pip-audit-report.json
          if-no-files-found: warn
```

### 9.3 Understand the Workflow

| Component | Purpose |
| :--- | :--- |
| `pip-audit -r requirements.txt` | Resolves the listed packages, including their dependencies, and checks them against vulnerability databases. |
| `-f json -o pip-audit-report.json` | Writes the full result as a JSON file. |
| `continue-on-error: true` | Lets the job continue when pip-audit exits with a failure because it found vulnerabilities. This makes the scan **report-only**. |
| `if: ${{ always() }}` | Runs the summary and upload steps even when the audit step failed. |
| `summarise_pip_audit.py` | Turns the JSON into a table in the run summary. |
| `upload-artifact` | Keeps the JSON file so you can download it. |

pip-audit exits with a failure status when it finds vulnerabilities. Because of `continue-on-error`, the audit step shows a failure icon but the job stays green.

### 9.4 Read the Result

1. Open Actions and select SCA - pip-audit, then open the latest run.
2. Open the run summary. Your initials, the number of vulnerable packages and a table of findings should appear.
3. Confirm that the table lists vulnerable packages such as Flask, Werkzeug or Requests. The exact list can change as new advisories are published.
4. Open the audit step and note its failure icon. Confirm the job itself is green.
5. Download the `pip-audit-report` artifact. Extract the ZIP using Extract All and open `pip-audit-report.json` in Notepad.

### 9.5 How to Read the Report

For each package with a non-empty `vulns` list, read:

| Field | Meaning |
| :--- | :--- |
| `name` and `version` | The package and the installed version. |
| `id` | The advisory identifier. |
| `aliases` | Other identifiers, such as a CVE number. |
| `fix_versions` | The versions that correct the issue. |
| `description` | A short explanation of the weakness. |

pip-audit does not give a severity rating. To judge how serious an issue is, search its CVE or advisory identifier in a public advisory database and read the severity there.

Work through three questions for each finding. Which package is affected? What is the weakness? Which version fixes it?

### 9.6 Think About the Finding

- Does the calculator even use the vulnerable code? A vulnerable library that your application never calls is usually a lower risk, but you still need to know.
- Can every issue be fixed by upgrading? Check whether a fix version is listed.

### Evidence for G4

Capture the run summary showing your initials and the findings table, the audit step’s failure icon beside the green job, and the JSON report open in Notepad. Keep repository identification visible.

---

## 10. G5 — DAST with OWASP ZAP

DAST tests the running application from the outside, the way a visitor or attacker would see it. It needs the application to start first.

### 10.1 Add the Summary Script

Create the file `scripts/summarise_zap.py`. It reads the ZAP JSON report and prints counts by risk level.

```python
import json
import os
from collections import Counter
from pathlib import Path

REPORT = Path("report_json.json")
RISKS = {"3": "High", "2": "Medium", "1": "Low", "0": "Informational"}
initials = os.getenv("STUDENT_INITIALS", "NOT-SET")
summary_file = os.getenv("GITHUB_STEP_SUMMARY")

lines = [f"## DAST summary - {initials}", ""]

if not REPORT.exists():
    lines.append("No ZAP JSON report was produced.")
else:
    data = json.loads(REPORT.read_text(encoding="utf-8"))
    alerts = []
    for site in data.get("site", []):
        alerts.extend(site.get("alerts", []))

    counts = Counter(str(alert.get("riskcode", "0")) for alert in alerts)

    lines.append("| Risk | Alerts |")
    lines.append("| --- | ---: |")
    for code in ["3", "2", "1", "0"]:
        lines.append(f"| {RISKS[code]} | {counts.get(code, 0)} |")
    lines.append("")
    lines.append(f"Total alert types: {len(alerts)}")
    lines.append("")

    if alerts:
        lines.append("| Risk | Alert |")
        lines.append("| --- | --- |")
        ordered = sorted(alerts, key=lambda a: -int(str(a.get("riskcode", "0"))))
        for alert in ordered:
            risk = RISKS.get(str(alert.get("riskcode", "0")), "Unknown")
            name = alert.get("alert") or alert.get("name") or "Unnamed alert"
            lines.append(f"| {risk} | {name} |")

text = "\n".join(lines) + "\n"
print(text)

if summary_file:
    with open(summary_file, "a", encoding="utf-8") as handle:
        handle.write(text)
```

Commit message:

```text
Add ZAP summary script
```

### 10.2 Add the DAST Workflow

Create `.github/workflows/dast.yml`, replace both occurrences of `AB` with your initials and commit to `main` with the message `Add ZAP DAST workflow`.

```yaml
name: DAST - OWASP ZAP
run-name: DAST - AB | ${{ github.event_name }} | ${{ github.ref_name }}

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

env:
  STUDENT_INITIALS: AB

jobs:
  scan:
    name: ZAP baseline scan
    runs-on: ubuntu-latest

    steps:
      - name: Check out repository
        uses: actions/checkout@v6

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Start the application
        run: nohup python app.py > flask.log 2>&1 &

      - name: Wait for the application
        run: |
          for i in $(seq 1 30); do
            if curl -fsS http://localhost:5000 > /dev/null; then
              echo "Application is responding on http://localhost:5000"
              exit 0
            fi
            sleep 1
          done
          echo "Application failed to start"
          cat flask.log
          exit 1

      - name: ZAP baseline scan
        uses: zaproxy/action-baseline@v0.15.0
        with:
          target: 'http://localhost:5000'
          cmd_options: '-a -I'
          allow_issue_writing: false
          fail_action: false
          artifact_name: zap-baseline-report

      - name: Summarise findings
        if: ${{ always() }}
        run: python scripts/summarise_zap.py

      - name: Show application log
        if: ${{ always() }}
        run: cat flask.log || true
```

### 10.3 Understand the Workflow

| Component | Purpose |
| :--- | :--- |
| `pip install -r requirements.txt` | Installs the application’s dependencies on the runner. |
| `nohup python app.py ... &` | Starts the Flask application in the background. |
| Wait loop with `curl` | Waits until the application answers on port 5000, and fails clearly if it never does. |
| `zaproxy/action-baseline` | Runs the ZAP baseline scan in a container against the running application. |
| `target: 'http://localhost:5000'` | The application to scan. |
| `cmd_options: '-a -I'` | `-a` adds the alpha-quality passive rules; `-I` stops warnings from failing the run. |
| `allow_issue_writing: false` | Stops the action creating a GitHub issue. |
| `fail_action: false` | Keeps the scan **report-only**. |
| `artifact_name` | The name of the uploaded report files. |
| `summarise_zap.py` | Prints alert counts and names in the run summary. |
| `Show application log` | Prints the application’s log to help with debugging. |

The baseline scan crawls the application for a short time and checks the responses it sees. It does not send attack payloads, which is why it is safe as a first step. A full scan would attack the application actively, so it should run only against your own system.

ZAP’s own documentation describes the baseline scan as running the spider and then waiting for passive scanning to finish.

### 10.4 Read the Result

1. Open Actions and select DAST - OWASP ZAP, then open the latest run.
2. Confirm the application started and the scan step finished.
3. Open the run summary. Your initials, a count by risk level and a list of alert names should appear.
4. Download the `zap-baseline-report` artifact, extract it and open `report_html.html` in your browser.
5. Read the summary of alerts, then open one alert. Find its description, the affected address and the suggested solution.

Typical alerts for this application include a missing Content Security Policy, a missing anti-clickjacking header, a missing `X-Content-Type-Options` header and a server version disclosure. The exact list depends on the ZAP version.

### 10.5 How to Interpret a Scan

1. Count the High, Medium, Low and Informational alerts.
2. Start with the highest risk.
3. Read the description and the solution text.
4. Decide whether the fix belongs in application code, in configuration or in the way the application is deployed.
5. Note findings that you cannot fix in code. For example, a development server announces its own version.

Many baseline findings are missing security headers. These are configuration problems, not mistakes in the calculator’s logic.

### Evidence for G5

Capture the run summary with your initials and the alert counts. Capture the ZAP HTML report beside the run summary, showing the alert list. Capture one opened alert showing its description and solution.

---

## 11. G6 — Fix the Findings and Scan Again

Now you will fix what the three scans found and compare the results. Make the fixes in one pull request so that all three workflows run on the same change.

### 11.1 Create the Fix Branch

1. Return to Code and select `main`.
2. Open the branch selector.
3. Enter `fix-security-findings` and create the branch from `main`.
4. Confirm the selector now shows that branch.

### 11.2 Fix the SAST Finding and Add Security Headers

1. Open `app.py` on the fix branch and select edit.
2. Replace the whole `if __name__ == "__main__":` block at the bottom with the code below. The first part adds security headers; the second removes debug mode and limits the server to your own machine.

```python
@app.after_request
def add_security_headers(response):
    response.headers["Content-Security-Policy"] = (
        "default-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'"
    )
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["Referrer-Policy"] = "no-referrer"
    response.headers["Permissions-Policy"] = "geolocation=(), microphone=(), camera=()"
    response.headers["Cross-Origin-Resource-Policy"] = "same-origin"
    response.headers["Cross-Origin-Opener-Policy"] = "same-origin"
    return response


if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5000)
```

3. Commit to `fix-security-findings` with the message `Fix debug mode and add security headers`.

What each header does:

| Header | Purpose |
| :--- | :--- |
| `Content-Security-Policy` | Allows content only from the same site, and stops other sites framing the page. |
| `X-Content-Type-Options` | Stops the browser guessing content types. |
| `X-Frame-Options` | Stops the page being shown inside a frame on another site. |
| `Referrer-Policy` | Stops the address of the page being passed to other sites. |
| `Permissions-Policy` | Turns off browser features the page does not use. |
| `Cross-Origin-Resource-Policy` and `Cross-Origin-Opener-Policy` | Isolate the site from other sites. |

The strict Content Security Policy works because the calculator’s styles and script are in separate files. Inline scripts would have been blocked.

### 11.3 Fix the SCA Findings

1. Open `requirements.txt` on the same branch and select edit.
2. Replace its entire contents with:

```text
flask==3.1.3
werkzeug==3.1.9
requests==2.34.2
```

3. Commit with the message `Upgrade vulnerable dependencies`.

The `urllib3` line has been removed. The newer `requests` brings in a suitable `urllib3` on its own, so you no longer pin an old version. Flask and Werkzeug are upgraded together because they must stay compatible.

These versions were the newest releases at the time this guide was written. Your report’s `fix_versions` are the authority. If the next scan still lists a vulnerable package, apply the fix version it shows and scan again.

### 11.4 Open the Pull Request

1. Select Compare & pull request, or Pull requests → New pull request.
2. Set:
   - Base: `main`
   - Compare: `fix-security-findings`
3. Use the title `AB — Fix security findings`, replacing `AB`.
4. Add the description:

   ```text
   Disable debug mode, add security headers and upgrade dependencies.
   ```

5. Create the pull request. Do not merge it yet.
6. Wait for the three workflows to finish. Open each from the pull request checks or from Actions.

### 11.5 Compare the Results

| Scan | What you should see now |
| :--- | :--- |
| SAST | The debug-mode alert is no longer reported on the pull request. |
| SCA | The summary lists far fewer vulnerable packages, ideally none. |
| DAST | The application still starts, and fewer alerts appear, mainly header-related ones removed. |

Some DAST alerts usually remain, for example a server version disclosure from the development server. Not every finding can or should be fixed in application code. Record which remain and why.

### 11.6 Merge and Confirm

1. Check that the application started in the DAST run. If it did not, read the application log in the run.
2. Merge the pull request after the latest checks have finished.
3. Open Actions and confirm the three workflows run again on `main`.
4. Open Security → Code scanning. The debug-mode alert should now show as fixed or closed once the new analysis of `main` completes.

A fixed finding is evidence that the scan and the code agree. It does not prove the application is secure.

### Evidence for G6

Capture the pull request showing the three completed checks and the changed files. Capture the SCA summary after the fix and the DAST summary after the fix, each showing your initials. Capture the Security tab showing the debug-mode alert as fixed or closed.

### Expected Progression

| Stage | SAST | SCA | DAST |
| :--- | :--- | :--- | :--- |
| G3–G5 baseline | Debug-mode alert open | Several vulnerable packages | Several alerts, including missing headers |
| G6 after fix | Alert fixed | Few or none | Fewer alerts; some remain |

---

## 12. Small Applied Practical Assessment

Parts A and B show how a new dependency enters a project and how a security gate stops it. Retain all existing files and workflows. AI use is optional.

### Part A — Add a Vulnerable Dependency

#### A1. Create the Branch

From the latest `main`, create `assessment-new-dependency` using the branch selector.

#### A2. Add the Dependency

Edit `requirements.txt` on that branch and add one line at the end:

```text
pyjwt==1.7.1
```

This is an old release of a JSON Web Token library. The calculator does not use it; it stands in for a dependency a developer adds without checking it.

Commit with the message:

```text
Add PyJWT dependency
```

#### A3. Open the Pull Request and Read the Report

1. Open a pull request from `assessment-new-dependency` into `main`. Include your initials in the title, for example `AB — Add dependency`.
2. Wait for the SCA workflow to finish.
3. Open its run summary and find the new package in the findings table.
4. Record, for each advisory shown, the identifier and the fix versions.

The SCA scan is still report-only, so the run stays green even though a vulnerable package was added. Do not merge yet.

#### Evidence for Part A

Capture the pull request showing the changed `requirements.txt`, and the SCA run summary listing the new package with its advisory and fix versions. Keep your initials visible.

### Part B — Turn the SCA Scan into a Gate

#### B1. Make the Scan Block Changes

1. On the same `assessment-new-dependency` branch, edit `.github/workflows/sca.yml`.
2. Delete the line `continue-on-error: true` from the `Run pip-audit (report only)` step. Change nothing else.
3. Commit with the message:

   ```text
   Make SCA a blocking check
   ```

4. Wait for the SCA workflow on the pull request.

The audit step now fails the job when it finds vulnerabilities. The summary and upload steps still run because of `always()`.

#### B2. Observe the Blocked Change

Confirm that the SCA check on the pull request is now failing and that the summary still lists the PyJWT finding. Capture this before repairing it.

#### B3. Repair and Merge

1. Edit `requirements.txt` and change the PyJWT line to:

```text
pyjwt==2.10.1
```

2. Commit with the message `Upgrade PyJWT`.
3. Wait for the latest checks. The SCA check should pass. If it still fails, read the fix version in the report and apply it.
4. Confirm the changed files show the gate and the upgraded version.
5. Merge after the latest checks pass.

A failing check blocks a merge only if the repository enforces it, for example through branch protection or rulesets. Configuring those rules is outside the required activities. Follow the school’s rules and do not merge on a failing check.

#### Evidence for Part B

Capture the failing SCA check with its summary, the repaired pull request with the passing check and the merged state. Keep your initials visible.

### Expected Check Progression

| Stage | SCA scan type | Expected result |
| :--- | :--- | :--- |
| After G6 | Report only | Clean or nearly clean |
| Part A with PyJWT 1.7.1 | Report only | Green run, new finding listed |
| Part B gate with PyJWT 1.7.1 | Blocking | Failing check |
| Part B with PyJWT 2.10.1 | Blocking | Passing check |

Do not delete the scan, ignore findings or edit the report to obtain a pass. If a finding has no fix available, record it, and see Section 16 for how a justified exception is handled.

---

## 13. Reflection

Write approximately 100–150 words covering:

1. One difference between SAST, SCA and DAST that you understood better through your own work.
2. How you decided which finding to fix first, or how you checked an explanation using this guide, official documentation or an optional AI tool.
3. One limitation, safety consideration or improvement you would apply next, such as what a green scan does not tell you.

Use a specific example, such as the debug-mode alert, a vulnerable package, a missing header or the security gate.

If you used AI, include one example of how you evaluated and verified its response. If not, describe your documentation and execution checks instead.

No additional report is required.

---

## 14. AI/LLM Usage Declaration

Place a brief declaration after your reflection. It is outside the reflection’s suggested word count.

### If You Used AI

> I used [tool name] to help with [specific question or task]. I checked its response by [documentation and/or execution checks]. I [used, adapted or rejected] the suggestion because [brief reason]. My screenshots show my own execution.

Acknowledge other assistance if applicable, including help with reflection wording.

### If You Did Not Use AI

> I did not use an AI/LLM tool for this practical.

No explanation for not using AI and no conversation transcript are required.

---

## 15. Assessment Criteria

Your work will be reviewed against the following criteria.

| Component | Criteria |
| :--- | :--- |
| G1 — Readiness | Creates and personalises a repository and checks the Security tab. |
| G2 — Application | Creates the Flask calculator, page files and dependency list with the required identification. |
| G3 — SAST | Configures CodeQL, shows a successful run and identifies the debug-mode finding, its severity and its location. |
| G4 — SCA | Configures the dependency audit, shows the findings and reads a package, advisory and fix version from the report. |
| G5 — DAST | Configures the ZAP baseline scan, shows the running application scanned and reads an alert’s description and solution. |
| G6 — Fix and re-scan | Fixes the findings in one pull request, shows all three scans on the change and compares the results before and after. |
| Assessment Part A | Adds a dependency and identifies the new advisory and fix version in the report. |
| Assessment Part B | Converts the SCA scan into a gate, shows the blocked change and merges only after a passing check. |
| Reflection | Explains specific learning, verification and a meaningful limitation or improvement. |
| AI declaration | Accurately states whether AI was used and describes assistance and checks if applicable. |
| Evidence quality | Provides readable, authentic screenshots with identification and relevant repository, alert, report and run context. |

AI use is optional. The same criteria apply whether or not you use AI.

If work is incomplete, provide the actual state and available evidence. Identify the unfinished step rather than claiming a result that your evidence does not demonstrate.

---

## 16. Troubleshooting and Using AI Effectively

Investigate one check at a time. Read the actual message before changing files.

### 16.1 Choose the Starting Point

```text
No run? → Check file path, branch and event.
SAST: no alert? → Check the run finished and you are on main.
SCA: no report? → Read the audit step output.
DAST: app failed? → Read the application log.
Permission error? → Check the permissions block.
Unexpected counts? → Check the version and the date; advisories change.
```

### 16.2 Account, Actions or Code-Scanning Restrictions

Confirm you are in your own repository and have the required access. Review the school’s policy and whether your repository visibility and plan support code scanning.

Do not enable billing, create an unauthorised runner or bypass restrictions. Capture the limitation and record execution as incomplete.

### 16.3 No Run Appears

Check:

- The workflow path is exactly `.github/workflows/sast.yml`, `sca.yml` or `dast.yml`.
- The file was committed, not left as an unsaved edit.
- The default branch is `main`.
- The event is a push to `main`, a pull request targeting `main` or a manual run.
- Actions is not disabled for the repository.

### 16.4 CodeQL Finishes but No Alert Appears

Check that the run completed successfully, that you are viewing the `main` branch in the Security tab and that `app.py` is in the repository root. Allow a short time after the run for the alert to appear. If the run failed with a message about uploading results, check the `security-events: write` permission and whether code scanning is available for the repository.

### 16.5 CodeQL Says Code Scanning Is Not Available

Code scanning for private repositories depends on the account plan. Record the message, and use a repository visibility that the school permits and that supports it.

### 16.6 pip-audit Cannot Resolve the Dependencies

If the audit step fails with a resolution or installation error rather than a list of vulnerabilities, check `requirements.txt` for typing mistakes and for versions that are incompatible with each other. Flask and Werkzeug must be upgraded together. If there is no JSON file, the summary reports that none was produced.

### 16.7 The SCA Report Is Not What the Guide Describes

Advisory databases change over time, so the packages and counts you see can differ from an earlier run. This is normal. Use your own report as the source of truth, and record the date you scanned.

### 16.8 A Vulnerability Has No Fix

Sometimes no fixed version exists, or the vulnerable code is not reachable in your application. Record the finding and your reasoning in your reflection or evidence. In a real project, a team may document an exception and add the identifier to the tool’s ignore list. Do not use an ignore list merely to obtain a pass.

### 16.9 The Application Fails to Start in the DAST Job

Open the DAST run and read the application log step. Check that all files, including `templates/index.html` and the `static` files, are in the right folders. After the G6 changes, confirm the dependency versions install together.

### 16.10 ZAP Cannot Connect to the Application

Check that the wait step found the application on port 5000. ZAP’s documentation says that if a scan cannot reach its target, the problem is often Docker networking rather than ZAP itself. Do not change the target address unless you understand why.

### 16.11 The ZAP Report Is Missing

Check that the scan step finished. The JSON summary reports that no report was produced if the scan step failed before writing files. Open the artifact list on the run summary page.

### 16.12 Permission Errors

A message such as “Resource not accessible by integration” points to a missing permission. Restore the `permissions` block exactly as supplied. Runs from forks receive reduced permissions, which is why this practical uses your own repository.

### 16.13 The Pull Request Still Shows Old Results

Open the latest run and check the commit. Confirm the fix was committed to the pull request’s branch. Old runs remain in history.

### 16.14 Identification Is Not Visible

Check your initials on the calculator page, in the run titles and in `STUDENT_INITIALS` in the workflows. Arrange the report and the run summary together. Do not add identification afterwards.

### 16.15 Optional AI Troubleshooting Prompt

```text
I am completing a browser-based DevSecOps practical on GitHub Actions.
My computer uses Windows. The scans run on ubuntu-latest.
The tools are CodeQL (SAST), pip-audit (SCA) and OWASP ZAP baseline (DAST).
The application is a small Flask calculator.

Activity:
[Enter the activity]

Event and branch:
[Enter the actual event, base branch and working branch]

Relevant file or step:
[Paste only the relevant non-sensitive content]

Exact message or finding:
[Paste the message or finding name]

Expected result and checks already completed:
[Explain briefly]

Please suggest one safe diagnostic check at a time.
Do not suggest disabling a scan, hiding a finding or widening permissions.
Do not suggest scanning any system I do not own.
Explain how I can verify the result by re-running the scan.
```

Compare advice with your files, your own reports and official documentation. A plausible explanation is not proof that a finding is fixed.

### 16.16 Record Partial Progress Honestly

Capture the actual error or state with your initials or another identifier that demonstrates the work is your own. Place it under the correct heading, briefly identify the unfinished step and declare any AI assistance used.

---

## 17. Final Submission Checklist

### Details and Guided Activities

- [ ] My name, student ID, class and repository URL are included.
- [ ] G1 shows my personalised repository and the Security tab.
- [ ] G2 shows the application files and the `app.run` line.
- [ ] G3 shows the CodeQL run and the debug-mode alert with its location.
- [ ] G4 shows the SCA summary, the audit step beside the green job, and the JSON report.
- [ ] G5 shows the DAST summary, the ZAP report and one opened alert.
- [ ] G6 shows the pull request with three checks, and the SAST, SCA and DAST results after the fix.

### Applied Assessment

- [ ] Part A shows the added dependency and its advisory in the SCA summary.
- [ ] Part B shows the blocking SCA check, the repair and the merged pull request.

### Reflection and Declaration

- [ ] My reflection is approximately 100–150 words and uses a specific example.
- [ ] If I used AI, I evaluated and verified relevant suggestions.
- [ ] My declaration accurately states whether and how I used AI.

### Evidence and Document Quality

- [ ] Every screenshot includes my initials or another identifier that demonstrates the work is my own, alongside the relevant work.
- [ ] Identification was visible during capture, not added afterwards.
- [ ] Screenshots are readable and under the correct headings.
- [ ] I captured each finding before fixing it.
- [ ] Relevant alert, package, report and run information is visible.
- [ ] I have not confused a green run with a clean result.
- [ ] Incomplete activities are identified honestly.
- [ ] Unrelated private information is excluded.
- [ ] I am submitting one `.docx` file only.

---

## 18. After Capturing Your Evidence

Keep the repository, runs, pull requests and alerts until review is complete and any retention instructions issued by the school have been met.

This repository contains deliberately weak code and outdated libraries from the earlier stages in its history. Do not deploy it, and do not reuse its code. If the school asks you to remove it afterwards, change the repository visibility or delete the repository, following the school’s instructions.

### Project File Summary

The student project has these files:

```text
security-scan-ab/
├── README.md
├── app.py
├── requirements.txt
├── scripts/
│   ├── summarise_pip_audit.py
│   └── summarise_zap.py
├── static/
│   ├── app.js
│   └── style.css
├── templates/
│   └── index.html
└── .github/
    └── workflows/
        ├── sast.yml
        ├── sca.yml
        └── dast.yml
```

The teaching guide itself can be published as a single `README.md` in a separate teaching repository. Students create the files above in their own learning repository.

### Optional Follow-Up

These activities are not required and need no additional submission evidence:

- Read about OWASP Dependency-Check, a second SCA tool whose Python support is more limited than pip-audit.
- Read about the ZAP full scan, which actively attacks an application. Use it only against your own system.
- Combine the three workflows into a single pipeline where DAST runs only after SAST and SCA succeed.
- Read how a team records and reviews accepted risks.

Complete the required activities, evidence and reflection before attempting optional work.

---

## Official Documentation

- [About code scanning with CodeQL](https://docs.github.com/en/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning)
- [CodeQL query help: Flask app is run in debug mode](https://codeql.github.com/codeql-query-help/python/py-flask-debug/)
- [pip-audit](https://github.com/pypa/pip-audit)
- [ZAP baseline scan](https://www.zaproxy.org/docs/docker/baseline-scan/)
- [ZAP baseline GitHub Action](https://github.com/zaproxy/action-baseline)
- [Diagnosing ZAP Docker problems](https://www.zaproxy.org/docs/docker/diagnosing-problems/)

Use the equivalent control if the GitHub website displays different interface wording.
