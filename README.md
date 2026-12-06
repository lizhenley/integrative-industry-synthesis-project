
# AI-Enhanced Instructional Planning and Decision Support System

## Project 7: Integrative Industry Synthesis

### Industry
Higher Education

## Project Overview

This project demonstrates an integrated AI decision-support system designed to assist faculty with classroom activity planning.

The prototype combines educational data analysis, machine learning, and agentic decision logic to recommend instructional activities and support strategies based on synthetic student performance indicators and instructor-defined constraints.

## Integration of Previous Projects

- **Project 2: Data and Statistical Reasoning** — Synthetic data validation, descriptive statistics, and exploratory analysis.
- **Project 3: Machine Learning Foundations** — Logistic regression classification and performance evaluation.
- **Project 6: Agentic AI Systems** — Activity lookup, constraint validation, decision logic, and session logging.

## System Workflow

1. Generate and analyze synthetic educational data.
2. Train and evaluate a logistic regression classifier.
3. Generate a synthetic instructional support prediction.
4. Accept instructor inputs for topic, learning objective, and available time.
5. Recommend a matching classroom activity and support strategy.
6. Record the decision for review.
7. Require instructor approval before instructional use.

## Repository Contents

| File | Description |
| --- | --- |
| integrated_industry_system.ipynb | Integrated system implementation, evaluation, and reproducibility verification |
| module_summary.pdf | Integrative synthesis paper |
| system_architecture.png | System architecture diagram |
| requirements.txt | Version-specific Python dependencies |
| README.md | Project documentation and reproduction instructions |

## Tested Execution Environment

The implementation was tested using the following environment:

| Component | Configuration |
| --- | --- |
| Execution environment | Google Colab |
| Python version | 3.13.18 |
| Operating system | Linux |
| Architecture | x86_64 |
| Hardware accelerator | None (CPU execution) |

The implementation does not require a GPU, external datasets, API keys, or access to student records.

## Dependency Versions

The following package versions were used during reproducibility testing:

| Package | Tested Version |
| --- | --- |
| numpy | 2.4.6 |
| pandas | 2.2.3 |
| matplotlib | 3.10.0 |
| scikit-learn | 1.6.1 |

These versions are specified in requirements.txt.

The notebook also includes a dependency installation cell before importing the required libraries.

## Reproduction Instructions

### Option 1: Google Colab (Recommended)

Google Colab is the tested execution environment for this project.

1. Download integrated_industry_system.ipynb from this repository or open it directly in Google Colab.
2. Select a Python 3 runtime with no hardware accelerator.
3. Confirm that the Python version matches the documented tested environment.
4. Select Runtime > Disconnect and delete runtime to remove any existing session state.
5. Connect to a fresh runtime.
6. Execute the dependency installation cell at the beginning of the notebook.
7. Restart the session if required after dependency installation.
8. Select Runtime > Run all to execute the notebook from beginning to end.
9. Review the model evaluation, agent evaluation, decision log, and architecture diagram.
10. Review the reproducibility verification output at the end of the notebook.

Google Colab manages its runtime versions. If the available Python version differs from the tested version, equivalent results are not guaranteed.

### Option 2: Local Python Environment

Local execution is an alternative configuration and has not been independently tested.

Use Python 3.13.18 where available.

Clone the repository:

```bash
git clone https://github.com/lizhenley/integrative-industry-synthesis-project.git
cd integrative-industry-synthesis-project
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment on macOS or Linux:

```bash
source .venv/bin/activate
```

For Windows:

```bash
.venv\Scripts\activate
```

Install the documented dependencies:

```bash
python -m pip install -r requirements.txt
```

Install Jupyter Notebook if it is not already available:

```bash
python -m pip install notebook
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open integrated_industry_system.ipynb and execute the notebook cells in order.

The Google Colab file download cells should be skipped or replaced with local file-saving operations when executing outside Colab.

## Reproducibility Controls

The implementation includes the following reproducibility measures:

- Exact versions for the four primary third-party dependencies.
- Documented Python version and execution environment.
- Fixed random seed of 42 for synthetic data generation.
- Fixed random state of 42 for the training and testing split.
- Synthetic data generated directly within the notebook.
- No reliance on external datasets or API services.
- Explicit dependency version verification.
- Repeatable model and agent evaluation scenarios.
- Recorded execution outputs within the notebook.

## Clean-Environment Execution Results

The implementation was tested in a fresh Google Colab runtime using the documented dependency versions.

The reproducibility test produced the following results:

| Verification Measure | Result |
| --- | --- |
| Python version | 3.13.18 |
| NumPy version verification | PASS |
| pandas version verification | PASS |
| Matplotlib version verification | PASS |
| scikit-learn version verification | PASS |
| Model accuracy | 77.5% |
| Integrated agent tests | 8 of 8 passed |
| Logged demonstration decisions | 3 |

The clean-environment execution reproduced the original model accuracy and integrated agent evaluation results.

The executed reproducibility verification cell and its output are included in Part 9 of integrated_industry_system.ipynb as supporting evidence.

The documented results establish reproducibility within the tested configuration. They do not guarantee identical behavior across every Python version, operating system, or future dependency release.

## Evaluation Results

The logistic regression model achieved 77.5% accuracy on the synthetic test dataset, with nine incorrect classifications.

The integrated agent passed eight of eight predefined behavioral tests.

These results demonstrate prototype functionality, not validated effectiveness with actual students.

## Responsible AI

The system uses synthetic data and does not access real student records. It does not automatically assign grades, modify courses, or communicate with students.

All recommendations require instructor review.

## Limitations

The model uses constructed synthetic labels and has not been validated for real-world student support prediction.

The activity catalog is limited, topic matching is exact, and the system does not allocate additional time for instructional scaffolding.

The prototype is intended for demonstration and evaluation rather than operational deployment.
