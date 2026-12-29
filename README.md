# Freelance Rate Calculator

A free calculator that works out the hourly rate, day rate and project price a freelancer needs to hit an income goal, after taxes, business expenses and time off. No sign-up, and nothing is stored on a server.

**Live site:** https://bryanbyfield0-creator.github.io/freelance-rate-calculator/

## Features

- Inputs for desired annual take-home income, yearly business expenses, estimated tax rate, weeks off, billable hours per week, and an optional profit buffer.
- Results: recommended and minimum hourly rate, day rate (8 hours), weekly, monthly and annual revenue targets, and billable hours per year.
- Quick project price from estimated hours, with a 15% scope-creep cushion.
- Shareable link that keeps the entered numbers.
- The formula explained on the page, plus an FAQ and an About page.

## How it works

Take-home income is grossed up for tax, expenses are added to get the revenue needed, and that revenue is divided by billable hours per year: (52 − weeks off) × billable hours per week.

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000/.

## Built with

HTML, CSS and JavaScript.
