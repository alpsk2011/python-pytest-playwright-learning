# Python + Pytest + Playwright Learning Project

A practical 21-day learning journey to build an interview-ready E-commerce UI/API automation framework using Python, Pytest and Playwright.

## Learning roadmap

- **Days 1–7:** Python foundations, data structures, functions, OOP, exceptions and decorators.
- **Days 8–14:** Pytest discovery, assertions, fixtures, parametrization, markers, hooks and reporting.
- **Days 15–21:** Playwright Python, locators, waits, browser lifecycle, Page Object Model, API testing, parallel execution and framework integration.

See [Learning Plan.md](Learning%20Plan.md) for daily exercises and interview questions.

## Daily study routine

- 45 minutes: concepts
- 60 minutes: guided coding
- 45 minutes: independent exercises
- 30 minutes: interview questions and revision

## Setup

Python 3.10+ is recommended.

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\\Scripts\\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
playwright install chromium
```

Run tests:

```bash
pytest
pytest -v
pytest -k "test_name"
```

## Repository layout

- `python_practice/` — Python coding exercises
- `pytest_practice/` — focused Pytest examples
- `ecommerce_automation/` — the integrated UI/API automation framework
- `learning_material/` — notes and interview preparation

## Progress

Update the progress table in [Learning Plan.md](Learning%20Plan.md) as each day is completed independently.

## Learning principles

1. Understand the concept before memorizing syntax.
2. Attempt exercises independently before looking at solutions.
3. Keep tests readable and deterministic.
4. Prefer Playwright's auto-waiting and web-first assertions over fixed sleeps.
5. Commit meaningful progress regularly.
6. Never commit credentials, tokens, private data or company code.

## Portfolio note

This is a learning project. Use a permitted demo application and synthetic test data. Do not add proprietary code, screenshots, customer data or credentials from an employer.
