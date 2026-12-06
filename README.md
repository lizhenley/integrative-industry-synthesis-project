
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

## Evaluation Results

The logistic regression model achieved 77.5% accuracy on the synthetic test dataset, with nine incorrect classifications.

The integrated agent passed eight of eight predefined behavioral tests.

These results demonstrate prototype functionality, not validated effectiveness with actual students.

## Responsible AI

The system uses synthetic data and does not access real student records. It does not automatically assign grades, modify courses, or communicate with students.

All recommendations require instructor review.

## Repository Contents

- `integrated_industry_system.ipynb` — Integrated system implementation and evaluation.
- `module_summary.pdf` — Integrative synthesis paper.
- `system_architecture.png` — System architecture diagram.
- `requirements.txt` — Python dependencies.

## Running the Project

1. Open `integrated_industry_system.ipynb` in Google Colab.
2. Run the notebook cells in order.
3. Review the generated model metrics, recommendations, evaluation results, and architecture diagram.

The project does not require API keys or external student data.

## Limitations

The model uses constructed synthetic labels and has not been validated for real-world student support prediction.

The activity catalog is limited, topic matching is exact, and the system does not allocate additional time for instructional scaffolding.

The prototype is intended for demonstration and evaluation rather than operational deployment.
