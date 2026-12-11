# Finance Tracker

A simple money tracker that runs in the browser. Log your income and expenses, see where the money goes, set income goals and expense alerts with deadlines, and get a short summary of how you're doing.

![Entry page](screenshot.png)

## Features

- **Home:** a pie chart of your income or expenses grouped by sector, with a toggle between the two, and a button to delete all saved data.
- **Entry:** add an income or expense with a sector, an amount and a date (with a small dragon-and-gold animation).
- **History:** a table of every entry with its type, sector, amount, date and time.
- **Comment:** your top 3 income sources and top 3 expenses, plus a short comment on whether your income is higher than your spending.
- **Goal:** set an income goal with a deadline and watch the countdown meter.
- **Alert:** set an expense alert with a deadline and watch the countdown meter.
- **Summary:** total income, total expenses, your balance and a line showing how your balance changes entry by entry.

## Tech

- HTML, CSS and plain JavaScript, with no framework or build step
- [Chart.js](https://www.chartjs.org/) (loaded from a CDN) for the pie chart
- All data is saved in your browser's `localStorage`

## Run it locally

No install needed. Download the repo and open `index.html` in a browser. The navigation bar is loaded with `fetch`, so if the menu doesn't appear, serve the folder instead:

```
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Project structure

| File | What it does |
|------|--------------|
| `index.html` | Home with the pie chart |
| `dragon.html` | Add an income or expense entry |
| `history.html` | List of all entries |
| `comment.html` | Top sources and a short comment |
| `goal.html` | Income goals |
| `alert.html` | Expense alerts |
| `summery.html` | Totals and balance line |
| `nav.html`, `scrip.js` | Shared navigation bar |
| `style.css` | Shared styles |

## Notes

- All data stays in your own browser. It is not synced between devices, and clearing your browser data erases it.
