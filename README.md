# SMS Spam Classification + Error Analysis

> Project 11 of my ML roadmap, Part 5: Understanding & Interpretation

Classify SMS messages with TF-IDF + Logistic Regression, then manually analyse 100 errors to find what to fix first.

## 🎯 Goals
- TF-IDF + Logistic Regression baseline.
- Manually review 100 errors and label each one (wrong label, missing signal, rare case, ...).
- Output: a list of improvements ranked by estimated impact.

## 🧠 Understanding Check
- Why is manual error analysis often worth more than trying a bigger model?

## 📂 Project Structure
- `plan.md`: problem, metric and predictions (written before any code)
- `src/`: scripts, added step by step
- `reports/`: generated charts
- `lessons.md`: what I learned

## 📊 Data
SMS Spam Collection (UCI): 5,574 labelled messages. Alternative: customer reviews.

## 🚀 How to Run
```bash
pip install -r requirements.txt
```
_Run steps will be added as the project is built._

## 🚧 Status
Planning: `plan.md` must be completed before writing any code.
