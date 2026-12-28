# Trellisgate team dashboard

The team's working dashboard for selling and delivering Trellisgate's eight services: playbooks, prospects, emails, cold-call scripts and call log, an eight-week social plan with images, delivery checklists, proposals, prices and profit.

**This page and this repository are open to anyone with the link.** Never commit client information, contact details for individuals or passwords here.

## Using it

- Send colleagues the page link. They don't need a GitHub account.
- What each person types stays in their own browser. Use "Save progress file" at the bottom of the page to pass it on.
- For one shared pipeline that everyone updates, use the Claude version.

## Timesheet and Service share

- **Timesheet:** timer, time entries, weekly grid, approval, hours by person, activity and job, CSV download, and a team list you can edit.
- **Service share:** client jobs, how each fee is divided, what each person is due, who leads each service, and messages for sharing a service page.
- What you enter stays in your browser. It isn't put on this public page.

## Books and tax

- Money in and out, bank file import, invoices, profit and loss, directors' loan accounts, dividends, Corporation Tax estimate, VAT turnover check and return figures, and filing deadlines.
- The arithmetic is in `tax.js` and the screens are in `books.js`. Rates sit in `RATE` at the top of `tax.js`. Check them each April and after a Budget.
- It keeps records and estimates tax. It doesn't file anything with HMRC or Companies House.
- Entries stay in your browser on this public page. Never commit a progress file, bank file or year-end pack here.

## Prices

The dashboard reads the client website's price file, `prices.json` in the `trellisgate` repository. Change a price there and both sites follow. The Money tab lets you try prices first and copies the file for you.

## Files

- `services.js`: service playbooks and tender prospects
- `social.js` and `social/`: posts, video scripts and images
- `app.js`: Cyber Essentials prospects, emails, call scripts, proposals, built-in price list and saving
- `index.html`: page layout and guidance
- `ops.js`: timesheet and service share
- `icons/` and `hero.webp`: 3D images made for Trellisgate
- `fonts/`: Butler by Fabian De Smet (CC BY-SA 4.0), with Bodoni Moda numbers and Red Hat Text (OFL)

Remove any firm that asks to be taken off.
