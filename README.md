# Aurea Budget Planner

A small React product for people who want to plan a monthly budget and understand daily spending. It stores data locally in the browser and uses EUR amounts stored as integer cents.

## Three core features

1. Set or edit a separate budget for each month; review spent and remaining amounts and the percentage used.
2. Add, edit and delete expenses with a title, amount, date and category.
3. Browse a monthly calendar, select a day, review daily totals and move between months.

No bank connection, accounts, cloud synchronization, payments or financial recommendations are included. The unspent budget is a planning balance, not verified money in a bank account.

## Run and check

The application source lives in `Aurea/`. Use Node.js 22 LTS:

```sh
cd Aurea
npm ci
npm run dev
npm test
npm run build
npm run preview
```

Hash routing and relative build assets support GitHub Pages under `/aurea-budget-planner/`, including reloads on the About page. The production build generates an offline service worker. Physical phone installation and offline operation remain manual device checks.

## Week 4 delivery

- [Application URL after successful Pages deployment](https://karimzade.github.io/aurea-budget-planner/)
- [Learning journal](https://karimzade.github.io/learning-journal/demo.html)
- [One-page specification](https://karimzade.github.io/learning-journal/aurea-spec.html)
- [Five-minute video outline](https://karimzade.github.io/learning-journal/aurea-video-guide.html)

Files selected for the code explanation: `Aurea/src/BudgetContext.jsx`, `Aurea/src/Expenses.jsx`, and `Aurea/src/finance.js`. A recording guide does not substitute for the author's own explanation. The five-minute video and actual hours spent still need to be supplied by the author.

## Deployment

The GitHub Actions workflow installs dependencies in `Aurea/`, runs tests, builds the app, uploads `Aurea/dist`, and deploys to GitHub Pages. Enable Pages with the GitHub Actions build source in the repository settings. Do not commit node_modules or generated dist assets.

Data persists under `aurea-budget-v1` in localStorage for the current origin. Clearing browser data removes it. There is no backup/export or cross-device synchronization in this version.
