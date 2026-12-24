Expense Tracker

A mobile-first expense tracker inspired by Apple Card. It is a single HTML file with no build step.

Live site: https://expense-tracker-f5qr.onrender.com

Features

• Log, edit, delete and search expenses by card and category
• Summary screen with a card face colored by your top spending categories
• Card balance, with spending for each card
• Activity by week, month and year
• Monthly credit card limit with a progress meter
• Custom cards and categories
• PDF monthly summary report
• CSV export, plus JSON backup and import
• Light and dark mode

Using it on an iPhone

1. Open the live site in Safari.
2. Tap Share, then Add to Home Screen.
3. In Settings inside the app, set your cards and monthly limit.

Your data

Entries are stored in your browser on your device and are not sent to a server. Clearing website data removes them, so use Settings → Save backup regularly. To move to another device or browser, import that backup there.

An internet connection is needed to open the app.

Import format

Import a backup created by the app, or a CSV file with these columns:

date,card,category,amount,note
2026-12-24,Credit Card,Food,12.50,Lunch

Dates must be YYYY-MM-DD.

Deployment

Hosted as a Render Static Site.

Setting	Value
Branch	main
Build command	(empty)
Publish directory	.

The page must be named index.html and sit at the top level of the repository. After pushing a change, choose Manual Deploy → Deploy latest commit in Render.

Built with

HTML, CSS and JavaScript, with jsPDF 2.5.1 (loaded from cdnjs) for reports.