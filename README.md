# Publish on GitHub Pages (free)
1. Create a free account at github.com.
2. Click **+ > New repository**, name it `teshome-charity`, choose **Public**, create it.
3. Click **uploading an existing file**, drag in `index.html`, `content.js`, `README.md`, then **Commit changes**.
4. Open **Settings > Pages**. Source: **Deploy from a branch**; branch **main**, folder **/(root)**; **Save**.
5. After a few minutes the address appears there: `https://YOURNAME.github.io/teshome-charity/`
Everything in a public repository is visible to anyone: never upload donor or patient data or private documents.

# Update the site
Open `content.js` on GitHub, click the pencil, edit, **Commit changes**. If parts of the page go blank, check for a missing quote or comma (History shows the last change).
- Photos: **Add file > Upload files** into an `images/` folder (type `images/` before a name via Create new file if needed), then set the path and description. Use your own photos with written consent (parents for children; care with patients).
- Reports: upload PDFs to `reports/` and add a line under `reports`.

# Before opening donations
- [ ] Verify legal name, state registration and IRS status (IRS determination letter; Tax Exempt Organization Search on irs.gov).
- [ ] Check charitable solicitation registration rules in states where you ask for money.
- [ ] Open a bank account in the foundation's name.
- [ ] Choose a hosted payment service (e.g. Zeffy, Givebutter, Stripe Payment Links, PayPal); check its eligibility rules and fees.
- [ ] Publish privacy, refund and restricted-gift policies.
- [ ] Check Ethiopian import/donation rules for medical equipment (Ethiopian Food and Drug Authority) before buying.
Then set `donationUrl` and `donationsOpen: true`, and make a small test gift. Card details are never entered on this site.
