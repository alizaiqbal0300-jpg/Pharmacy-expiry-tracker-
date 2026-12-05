# Pharmacy Expiry Radar

A simple web app that helps a pharmacy track medicine expiry dates, sell stock in the right order, and cut medicine waste.

Built for **Arbiter Hacks V1** (Theme Track: *Rethinking Waste*) by Aliza Iqbal.

## What it does

- Add medicines by typing, or by taking a photo of the box (AI scan)
- Colors every medicine by expiry: expired, under 30 days, under 90 days, safe
- Sorts stock by expiry date so the oldest is sold first (FEFO)
- Mark units as sold, with cost and selling price
- Suggests an action for near-expiry stock: return to supplier or sell at a discount
- Shows safe disposal guidance for expired medicines
- Dashboard: money wasted, money recovered, units sold, profit from sales, profit after waste
- AI helper: action plan, questions about your stock, disposal steps

## How to run

No install needed. Download the repo and open `index.html` in a browser.

## Put it online with GitHub Pages

1. Go to the repo's **Settings** > **Pages**
2. Under **Branch**, choose `main` and `/ (root)`, then **Save**
3. After a minute, your site is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`

## About the AI features

The AI scan, action plan, questions and disposal steps run through Claude and only work when the page is opened inside Claude (claude.ai). On GitHub Pages they show an "AI is not available" message. Everything else works everywhere.

## Notes

- All data is saved in the browser only (localStorage). Nothing is sent to a server.
- This is a student project, not medical advice. Controlled drugs must be handled by local pharmacy rules.

## Tech

Plain HTML, CSS and JavaScript in one file. No frameworks.
