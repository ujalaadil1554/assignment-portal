# Assignment Submission Portal — Jenkins CI

**Student:** Ujala Adil  
**Registration Number:** FA23-BAI-045  
**Course:** DevOps for Cloud Computing (CSC418)

## 1. Project Description

A Flask-based Assignment Submission Portal integrated with Jenkins Continuous Integration (CI). The project uses a separate Jenkins Controller and Agent architecture to automate dependency installation, testing, report generation, artifact archiving, and report delivery.

## 2. Application Features

- Submit student name, registration number, assignment title, and URL.
- Validate required submission fields.
- Validate HTTP/HTTPS submission URLs.
- Display saved submissions.
- Execute automated tests using pytest.
- Generate JSON test reports.
- Deliver reports to a local Flask receiver.

## 3. Technologies Used

- Python 3.13
- Flask
- Pytest
- Jenkins
- Docker and Docker Compose
- Git and GitHub

## 4. Run the Application

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the application:

```bash
python app.py
```

Open: http://127.0.0.1:5000

## 5. Run Automated Tests

```bash
python -m pytest -v
```

The project includes three automated tests covering valid submissions, missing registration numbers, and invalid URLs.

## 6. Jenkins Controller-Agent Architecture

The CI environment uses two separate Docker containers:

**Controller:** `fa23-bai-045-jenkins-controller`

**Agent:** `fa23-bai-045-jenkins-agent`

**Agent Node:** `fa23-bai-045-linux`

**Agent Label:** `fa23-bai-045-linux`

The Controller is configured with zero built-in executors. The Agent executes pipeline jobs using its own workspace.

## 7. Jenkins Pipeline Stages

The Jenkins pipeline contains seven stages:

1. Checkout
2. Environment Check
3. Install Dependencies
4. Test
5. Generate Report
6. Archive Artifacts
7. Send Report

The pipeline captures test results and sends reports even when tests fail.

## 8. Report Receiver

Start the local report receiver:

```bash
python receiver.py
```

The receiver listens on:

`http://localhost:5001/report`

Configure the `REPORT_TOKEN` environment variable and the Jenkins Secret Text credential with ID `report-token` using the same secret value.

The receiver saves reports in `testreport.json`.

## 9. Failure and Recovery Testing

The CI pipeline was tested through:

- A successful build with all three tests passing.
- An intentional application validation defect that caused a test failure.
- Restoration of the original application code.
- A subsequent successful build.
- Agent shutdown and restart to demonstrate queued pipeline execution.

## 10. Resource Monitoring

Docker resource usage was checked using:

```bash
docker stats --no-stream
```

## 11. Evidence

Screenshots are maintained separately for:

- Jenkins Controller and Agent containers.
- Agent online status.
- Controller executors set to zero.
- Successful pipeline execution.
- Intentional failed build.
- Recovered successful build.
- Report receiver output.
- Archived artifacts and workspace.
- Build queue demonstration.
- Docker resource usage.