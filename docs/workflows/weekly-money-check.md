# Weekly Money Check

Trigger: weekly, Mondays 09:00 UTC by default. That day and time are a draft default only. Git-FED picks the final weekly day and time before this goes live.

What it does: drafts a weekly money report and opens it as a draft issue labeled `draft` and `money`. The report covers shop sales, Fanvue and DeviantArt, balances, and what pays best that week. It is a draft only. A person fills in the real numbers and Git-FED reviews it before anything happens with it.

What needs approval: the final weekly day and time, and anything done with the report after it is drafted. Publishing the report, posting any number from it, paying anyone, or moving any money each need Git-FED's explicit go for that action.

What it never does: it never posts, publishes, pays, or moves money. It never touches credentials, bank logins, or payment accounts. It never changes a price or a listing. It only writes a draft file and opens a draft issue.

File: `.github/workflows/weekly-money-check.yml`
