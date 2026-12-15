# Python + Pytest + Playwright Learning Project

**Plan:** 21 days | **Daily time:** 3 hours | **Starting level:** Beginner Pytest  
**Stack:** Python, Pytest, Playwright

## Goal

Build an interview-ready E-commerce UI/API automation framework using Python, Pytest, Playwright, fixtures, Page Object Model, reporting, and parallel execution.

## Daily study routine

- 45 min: learn concepts
- 60 min: code along
- 45 min: independent exercises
- 30 min: interview questions and revision

## Week 1 — Python foundations

### Day 1 — Variables, data types, operators, conditionals
**Exercises:** reverse a string without slicing; check a palindrome; count vowels; find the largest number in a list; validate an API response dictionary.  
**Interview:** What are Python's built-in data types? Difference between `==` and `is`? What is type casting? Difference between `break` and `continue`?

### Day 2 — Lists, tuples, sets
**Exercises:** remove duplicates while preserving order; find common elements; find the second-largest number; rotate a list.  
**Interview:** List vs tuple? Set vs list? How do you remove duplicates? What are mutable and immutable objects?

### Day 3 — Dictionaries and JSON/API data
**Exercises:** count character frequency; find duplicate values; parse a nested API response; safely access missing keys.  
**Interview:** Dictionary vs list? What do `get()`, `keys()`, `values()` and `items()` do? How do you handle nested JSON?

### Day 4 — Loops and functions
**Exercises:** prime number checker; factorial; Fibonacci sequence; reusable function to validate status codes; function with default arguments.  
**Interview:** What is a function? What is scope? Explain positional and keyword arguments. What are `*args` and `**kwargs`?

### Day 5 — OOP: classes, objects, inheritance
**Exercises:** create Browser, Chrome and Firefox classes; create a Login class; demonstrate constructor use.  
**Interview:** Class vs object? What is `self`? What is `__init__`? Explain inheritance and method overriding.

### Day 6 — OOP: polymorphism, encapsulation, abstraction, MRO
**Exercises:** implement browser-specific `launch()` methods; create a reusable test-data class; demonstrate multiple inheritance and MRO.  
**Interview:** Explain the four pillars of OOP. What is MRO? What is `super()`? Overloading vs overriding?

### Day 7 — Exceptions, decorators, modules
**Exercises:** handle invalid input; create a custom exception; write a timing decorator; organize functions into modules.  
**Interview:** try/except/finally? raise vs assert? What is a decorator? What is a generator? What does `yield` do?

## Week 2 — Pytest

### Day 8 — Pytest installation, discovery and first tests
**Exercises:** create a test file with five tests; run all tests; run one file and one test by keyword.  
**Interview:** What is Pytest? How does test discovery work? What naming conventions are used?

### Day 9 — Assertions and execution options
**Exercises:** validate login outcomes; assert response fields; run tests with `-v`, `-q`, `-k` and `-s`.  
**Interview:** What is an assertion? How does Pytest report failures? How do you run a specific test?

### Day 10 — Fixtures and fixture scopes
**Exercises:** create user-data and browser fixtures; use function and module scopes; observe setup/teardown order.  
**Interview:** What is a fixture? Explain function, class, module, package and session scopes. When would you use each?

### Day 11 — conftest.py, setup and teardown
**Exercises:** move shared fixtures to `conftest.py`; create setup/teardown using `yield`; share configuration across test files.  
**Interview:** What is `conftest.py`? How is it discovered? How does a yield fixture clean up resources?

### Day 12 — Parametrization
**Exercises:** test valid and invalid login data with `@pytest.mark.parametrize`; test multiple status codes and boundary values.  
**Interview:** What is parametrization? Difference between parametrizing a test and using a fixture with params?

### Day 13 — Markers, skip and xfail
**Exercises:** create smoke and regression markers; skip a platform-specific test; mark a known failing test as xfail.  
**Interview:** What are markers? Difference between skip and xfail? How do you select tests by marker?

### Day 14 — Configuration, hooks and reporting
**Exercises:** configure `pytest.ini`; generate an HTML report; explore a hook for customizing test behavior.  
**Interview:** What are Pytest hooks? How do you configure default options? How do you generate reports?

## Week 3 — Playwright Python and framework

### Day 15 — Playwright setup and browser lifecycle
**Exercises:** install Playwright; launch Chromium; navigate to a site; inspect browser, context and page.  
**Interview:** What is Playwright? Browser vs context vs page? Why use isolated contexts?

### Day 16 — Locators and assertions
**Exercises:** automate a login form; use role, label, placeholder, text and CSS locators; assert visibility and text.  
**Interview:** What are recommended locators? CSS vs XPath? What is auto-waiting? How do you handle strict-mode errors?

### Day 17 — Waits and browser interactions
**Exercises:** handle dropdowns, checkboxes, alerts, frames, new tabs and file uploads; avoid fixed sleeps.  
**Interview:** How does auto-waiting work? How do you handle a new page? How do you interact with frames?

### Day 18 — Playwright with Pytest fixtures
**Exercises:** create browser, context and page fixtures; close resources reliably; run tests headlessly and headed.  
**Interview:** How do you integrate Playwright and Pytest? Where should browser setup live? How do you isolate tests?

### Day 19 — Page Object Model
**Exercises:** create `LoginPage`, `ProductPage` and `CartPage`; keep locators and page actions in page classes; keep assertions in tests where appropriate.  
**Interview:** What is POM? Why use it? What belongs in a page class? How does POM improve maintainability?

### Day 20 — API testing, failure evidence and parallel execution
**Exercises:** call an API and validate status/body; capture screenshots on failure; run tests with `pytest-xdist`; review flaky-test causes.  
**Interview:** How do you test APIs? How do you capture failure evidence? How does parallel execution work? What causes flaky tests?

### Day 21 — Framework integration and mock interview
**Exercises:** run the full suite; add configuration and test data; produce a report; document setup and execution commands; explain the framework architecture aloud.  
**Interview:** Walk me through your framework. How are fixtures scoped? How is test data managed? How do you debug failures? How would you integrate CI/CD?

## Project structure target

```text
ecommerce_automation/
├── pages/
│   ├── login_page.py
│   ├── product_page.py
│   └── cart_page.py
├── tests/
│   ├── test_login.py
│   ├── test_products.py
│   └── test_cart.py
├── api_tests/
├── utilities/
│   ├── config.py
│   └── test_data.py
├── reports/
├── conftest.py
├── pytest.ini
└── requirements.txt
```

## Initial setup

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate

pip install pytest playwright pytest-playwright pytest-html pytest-xdist requests
playwright install chromium
```

## How to resume

Open this project plan and tell ChatGPT: **"Resume my Python Pytest Playwright learning project. I am on Day N."** Share your code or answers. Ask for a review, hints first, and then interview-style follow-up questions. Update your progress by marking a day complete only after you can solve its exercises independently.

## Progress log

| Day | Status | Notes / blockers |
|---|---|---|
| 1 | Completed | Practised strings, loops, conditionals, list traversal and API response dictionary validation. Reviewed `==` vs `is`, mutability, `break` vs `continue`, `append()` vs `extend()`. |
| 2 | Completed | Practised duplicate removal, common elements, second-largest number, right rotation, list/tuple/set properties, membership and time complexity, mutability, `append()` vs `extend()`. |
| 3–7 | Not started | Python foundations |
| 8–14 | Not started | Pytest |
| 15–21 | Not started | Playwright and framework |
