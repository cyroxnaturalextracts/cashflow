# Cyrox Cash Flow: how to use it

The cash flow management system for Cyrox Natural Extract (Pvt) Ltd. It tracks money in hand (bank accounts and cash, with the date and time each balance was checked), customer invoices, supplier bills, short-term loans (STL) and loans, and shows what will come in, what must go out, and whether a payment can be made on a given date. All amounts are in LKR.

## Opening it
- **Link:** https://cyroxnaturalextracts.github.io/cashflow/ (works in Chrome or Edge, on the PC and the phone).
- **PC:** double-click **Add desktop shortcut.cmd** in this folder once. It puts a **Cyrox Cash Flow** shortcut on the desktop that opens the system in its own Edge window.
- **Phone:** open the link in Chrome › ⋮ menu › **Install app** (or **Add to Home screen**). On an iPhone, open it in Safari › Share › **Add to Home Screen**.

## Signing in
- **Administrator:** use the same email and password as Cashbook. Both apps use the same cloud account.
- **Everyone else:** use the user name and first password the administrator gave you. At the first sign-in you create your own password (at least 8 characters, not your user name). Nothing opens until that is done.
- It asks for the password each time the app window or browser is opened. **Sign out** is at the bottom of the left menu (on a phone: the person button at the top).
- **Forgotten password:** a user asks the administrator for a reset. The administrator types their email and presses **Forgot password?**, which emails a link to set a new one. That new password then works for Cashbook too.

## Theme: light or dark
- **Theme** is in the left menu, under the pages (on a phone: the person button at the top). Choose **Light** or **Dark**.
- Each user has their own choice, kept on the device they chose it on. Until they choose, the system follows the device's own light or dark setting.

## Users and access
- **Only the administrator sees Users and access, System Management and Backup and restore.** Everyone else sees **Dashboard** to **Cash flow report**, and nothing below it.
- **You are always the administrator.** Your account is written into the app and into the security rules, so nobody else can manage users, backups or restores.
- **Add a user:** **Users and access** in the left menu (on a phone: **+ New › Users and access**) › **+ Add user**. Enter their name and a user name. The first password is the same as the user name, unless you type another one. Then choose:
  - **View only**: can't change anything (for example the Managing Director).
  - **Can edit all records**: can add and change everything from Bank and cash to Loans, but not customers, suppliers, categories, users or backups.
  - **Custom**: can edit only the sections you tick (Bank and cash, To receive, To pay and cheques, Short-term loans, Loans).
- **Give them their sign-in:** send them the link and their user name. Until they create their own password, anyone who knows the user name could sign in as them, so tell them privately and ask them to sign in the same day. The list shows **Not signed in yet** until they have done it.
- **Reset a password:** **Reset password** next to the user. The password becomes the user name again, the old password and every device signed in with it stop working, and the user creates a new password at the next sign-in. Nobody, not even the administrator, can see a user's own password.
- **Change or stop access:** **Edit** next to the user. **Switched off** or **Delete** takes effect at once, even if they are signed in.
- **In Firebase:** keep **Authentication › Settings › User actions › Enable create (sign-up)** ticked, or users can't be added or reset. An account made any other way sees nothing: only users on this page have access. Each reset leaves an old, unusable address in the Firebase user list; it can be deleted there.
- The security rules enforce all of this on Google's side, not only in the app: a view-only user can't change a record even with technical tricks, and nobody can see a record before replacing the first password.

## System Management
**System Management** is in the left menu, between **Cash flow report** and **Users and access** (on a phone: **+ New › System Management**). It has three lists: **Customers**, **Suppliers** and **Categories**.
- **Create:** open the list and press **+ Add customer**, **+ Add supplier** or **+ Add category**. Names you type on an invoice or bill are added by themselves.
- **Edit:** press **Edit** next to the name. If you change a name, the saved invoices, bills and customers that use it get the new name too. Amounts, due dates and payments stay as they are.
- **Nature of Supply:** on a supplier, what they supply (for example packaging or transport). It shows in the Suppliers list and in the suggestions on a bill, and the search finds it. It can also be entered on a bill, see below.
- **Credit days:** a customer has them per category, a supplier has one number that fills in the due date of new bills, and a category can have usual days for customers without their own.
- **Delete:** the button is there only when nothing uses the name. **Undo** appears for a few seconds.
- The same name cannot be added twice, even if it is typed a little differently.
- Only the administrator can open this page and change these lists. Other users still choose from the saved names when they enter an invoice or bill. A new name they type is kept on that invoice or bill and appears in these lists, where you can press **Edit** and complete it.

## Invoices and due dates
- **Customer:** start typing and saved names appear below. Click a name, or use the arrow keys and press Enter, to confirm it. A name that is not saved yet has its own line, **+ New customer**. The supplier field on a bill works the same way.
- **Category** comes after the customer on a sales invoice. Choose one from the list, or **+ New category** to type a new one. It is saved with the invoice, shown in the list, searchable, and in the CSV export.
- **Due date** fills in by itself from the invoice date, the customer and the category. You can always change it, and your date is kept. The note under the field says where the days came from.
- **Expected payment date** on a sales invoice fills in from the due date and follows it. Enter another date (a cheque date or a promised date) and yours is kept, even if the due date changes later. The forecast and the overdue status use this date.
- The days come from, in this order: the credit period agreed for the customer and category, then the category's usual credit days, then the customer's last invoice, then other customers in the same category if they all have the same days.
- Customers and their credit days are kept in **System Management** (**To receive › Customers** opens the same list). Changed credit days apply to new invoices only.
- **Duplicates are blocked:** an invoice number can be saved only once (INV-1001 and inv 1001 count as the same), and so can an invoice without a number for the same customer, date and amount. Supplier bills are checked per supplier. If only the customer, date and amount match but the numbers differ, the form warns and lets you save.
- Customer names and credit terms are private records in your cloud account. Never put them in these files: this repository is public.

## The chart on the dashboard: money in and money out
- **Weekly, Monthly, Yearly:** the buttons redraw the chart, the three totals and the table under it. The choice is remembered on that device.
  - Weekly: calendar weeks, Monday to Sunday: this week and the next 12, the same 13 weeks as in **Next 13 weeks**, plus up to 4 earlier weeks in which something was received or paid.
  - Monthly: this month and at least the next 5 (up to 11 if money is expected later), plus up to 6 earlier months.
  - Yearly: this year and the next (up to 5 more if money is expected later), plus up to 4 earlier years.
- **Reading it:** money in goes up from the line, money out goes down, on the same scale. One shade is what was really received or paid; the other is what is still expected from today, by expected date (see the key above the chart). Point at a column, tap it, or use the arrow keys to see its figures.
- **Overdue amounts are not in the chart**, because their date has passed. They are written under it.
- The figures come from the same calculation as the **Cash flow report** (`flowRows`), plus repayments: recorded STL repayments, and loan installments on their due date. The chart only reads the records.

## The To receive and To pay lists
Both pages work the same way.
- **Columns in To receive:** Date, Invoice number, Customer, Category, Amount, Received, Balance, Due date, Notes and Status.
- **Columns in To pay:** Date, Bill number, Supplier, Nature of Supply, Amount, Paid, Balance, Due date, Notes and Status.
- **Order of the rows:** from Z to A, so the latest one is always first. Invoices are sorted by their running number, highest first (the month name in front of it does not matter, and those without a number come last). Bills are sorted by bill date, latest first; of bills with the same date, the one entered last is first. It is the same in every box at the top.
- **Nature of Supply on a bill:** it is a field on the bill, and also on **Record payment made**. It fills in from the supplier. If the supplier has none yet, what you type is saved for the supplier too (when another user types it, it stays on that bill). If you type something different from the supplier's usual, it is kept for that bill only. To change it for all of a supplier's bills, edit the supplier in **System Management**.
- **Filter:** press the funnel next to a heading. Dates and amounts take a from and a to, the number and notes search for any part of the text, and Customer or Supplier, Category or Nature of Supply, and Status are lists to tick. Filters can be combined. The line above the list shows how many match and their total balance, and removes one filter or all of them. A filter works inside the box chosen at the top (Overdue, All to receive and so on), and is cleared when the app is reloaded or you sign out.
- **Move a column:** drag its heading to the new place. On a touch screen, drag the small dots on the heading; with the keyboard, use the arrow keys on them. The order is remembered on that device, separately for each page. **Put the columns back in order** undoes it. On a phone, each invoice or bill is a card and shows its details in the same order.
- **The ⋯ button** on each row has **Edit**, **Receive** (on a bill, **Pay**) and **Void**.
- **Void** keeps the invoice or bill and its number in the list, marked Void, but it is no longer counted in any total, forecast or report. A reason can be added. **Restore**, in the same menu, brings it back. If money was already received or paid on it, remove that in **Edit** first. Void ones are under **Void** and **All invoices** or **All bills**.

## Cheques
The **Cheques** page lists the post-dated cheques given to suppliers. On a phone, open it with the **Cheques** button on the To pay page.
- **Columns:** Cheque number, Supplier, For bill, Issued, Cheque date, Bank account, Amount and Status. They can be filtered and moved like the other lists. Waiting cheques come first, the nearest cheque date at the top.
- **Add a cheque:** press ⋯ on a bill, then **Issue a cheque**, or press **+ New cheque**. One cheque can pay several bills of the same supplier, and a bill can have more than one cheque. On a new bill, tick **I gave a cheque for this bill** to save both together. The same number on the same account is refused.
- **Waiting:** the bill shows **Cheque issued** and is still owed. The forecast takes the money out on the cheque date, not on the bill's due date. A bill with a waiting cheque can't be voided; cancel the cheque first.
- **Cleared by the bank:** marks the cheque as cleared and its bills as paid in one step, and asks whether the money is already out of the bank balance. The list shown while updating a bank balance has the waiting cheques too. **Not cleared** undoes it.
- **Returned by the bank** and **Cancel cheque:** the bill is owed again, on its own date. **Put back to waiting** undoes it.
- **Is there enough money for them?** compares the balance of each account with its cheques of the next 7 days. The Dashboard warns when an account is short, when cheques come up in the next 7 days, and when a cheque date has passed without the cheque being cleared.
- **From the Notes:** cheque numbers written in the Notes of bills are found and offered once, to check and add. Notes, amounts and payments are not changed.
- Cheques are saved inside the bills they pay, so backups include them, and access follows **To pay and cheques**.

## Bank balances and money received: each amount counted once
The bank balance is always the figure you saw at the bank. Marking an invoice received does **not** add to it unless you choose that, so the same money is never added twice to **Money in hand**. While money is already in the bank balance but its invoice is still open, the forecast would count it twice, so the app helps you close that gap:
- **Updating a balance:** if an account went up (or down), the form lists the open invoices (or bills), with matching amounts first. Tick the ones the money was for. They are marked received (or paid) as already in this balance.
- **Dashboard:** if a balance went up and no invoice is marked for it, **Needs attention** shows it. **Which invoice?** marks the invoice, and **Not an invoice** is for anything else, such as an STL drawdown.
- **Money received / Payment made:** choose the account, then either **already in this balance** (you entered the balance after the money came in) or **Add it to the balance** (it came in after your last balance check). If you later remove that receipt from the invoice, the balance is changed back, unless the balance has been updated since.

## Your data
- Every change is saved in your cloud account straight away (Google Firebase, project **cashbook-79cae**, the one Cashbook uses). Sign in on any day, on any device, and your records are there. The left menu shows **Saved in the cloud**.
- Offline, you keep working: changes stay on the device and upload when the connection is back.
- The records are stored at `companies/cyrox/records/…`, separate from Cashbook's books, the users you allow are listed at `companies/cyrox/members/…`, and their user names at `companies/cyrox/logins/…`. The security rules (`firestore.rules`) decide who can read or change them.

## Backups
- **Automatic, every 2 minutes (PC):** **Backup and restore › Choose backup folder**, pick your **Cash Flow Backups** folder (now in **H: › My Drive › Cash Flow Management System - Office**) and allow it. While the system is open on the PC, it saves `CashFlow-backup-latest.json` and one file per day (the last 60 days are kept) whenever something changed. Google Drive uploads them. After the PC restarts, the browser may ask once to allow the folder again: choose **Allow on every visit**.
- **By hand:** **Backup and restore › Download backup file**.
- **Restore:** **Backup and restore › Restore from a backup**, pick a file, then **Add to my records** (keeps everything you have and adds what is only in the file) or **Replace my records** (makes your records exactly the file, on every device).

## Updating the app
The app is hosted on GitHub Pages from the repository `cyroxnaturalextracts/cashflow`. After changing files, change `CACHE` in `sw.js` (for example to `cyrox-cashflow-2`), then in PowerShell in this folder:

```
git add -A
git commit -m "Update cash flow"
git push
```

GitHub Pages republishes within a minute or two, and open apps pick up the new version the next time they open online.

## Firebase security rules
`firestore.rules` holds the rules for the whole Firebase project: Cashbook's rule and the cash flow rule. If you ever change the rules in the Firebase console, paste all of this file, so neither app is locked out.

## Files
- `index.html`: the whole app (screens, calculations, sign-in, cloud saving, backups)
- `firebase-config.js`: the Firebase project settings (not secret; the security rules protect the data)
- `vendor/`: the Firebase library, the same one Cashbook uses
- `sw.js`, `manifest.webmanifest`, `icons/`: offline use and installing as an app
- `cyrox-logo.jpg`, `divine-extracts-logo.png`, `cashflow.ico`: logos and the desktop icon
- `Add desktop shortcut.cmd`: creates or updates the desktop shortcut
- `firestore.rules`: the security rules to paste into Firebase
