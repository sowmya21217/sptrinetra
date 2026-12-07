# sptrinetra.com — Trinetra PQReady

Single-page website for Trinetra's post-quantum readiness offering (PQReady).
Same design, logo and structure as the previous site; content rewritten for post-quantum security.

## Before going live (10 minutes)

1. **Turn on the contact form**
   - Go to https://web3forms.com, enter the Gmail address that should receive the messages,
     and copy the Access Key they email to it.
   - The email address is NOT written in the website: Web3Forms links it to the key,
     so visitors never see it.
   - In `index.html`, search for `YOUR_ACCESS_KEY_HERE` and paste the key there.
   - Submissions (name, organisation, email, phone, sector, message) arrive in your inbox.

2. **Optional: add phone / WhatsApp** in the contact section.
   Search `index.html` for `To add phone / WhatsApp` — the comment shows the exact line to copy.

3. **Replace `og-image.png`** (the preview picture shown when the link is shared on LinkedIn/WhatsApp).
   The current one is from the old AI site. Size: 1200 × 630 px.

4. Publish as before (the `CNAME` file keeps the sptrinetra.com domain).

## What changed

- `index.html` — new content: PQReady (Find · Plan · Fix · Prove), products, deadlines, data safety,
  who it's for, FAQ, contact section (form only, reply time, location, pilot form with sector).
  No email address is shown on the page.
- `sitemap.xml` — updated date.
- Unchanged: logo files, favicon, colours, fonts, CNAME, robots.txt.
