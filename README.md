# Staff Pay Scale Calculator

`index.html` is the calculator, with no outside dependencies. It shows the company logo
(`logo.png`) and uses `favicon.png` as the browser tab icon; keep both files next to `index.html`. Staff choose
their credential, their starting point (the standard starting rate or their current rate),
an expected yearly raise, and how many years to show. The page then shows:

- an estimate summary,
- a line chart of the hourly rate over time,
- a full pay scale table for every raise level from 1% to 5%.

The source spreadsheet is `Employee pay scale.xlsx`.

## Publishing on GitHub Pages (free)

1. Sign in at https://github.com. A free account is fine.
2. Click **New repository**. Name it, for example, `payscale`, and set it to **Public**.
   Free GitHub Pages requires a public repo, so anyone who has the link can open the page.
3. In the new repo, click **Add file → Upload files**, drag in `index.html`, and click
   **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, set *Source* to
   **Deploy from a branch**, set *Branch* to **main** and **/ (root)**, then click **Save**.
5. After about a minute the page is live at `https://<your-username>.github.io/payscale/`.
   Put that link in the employee handbook.

**Updating later:** upload a new `index.html` to the same repo. The link stays the same.
Changes go live within a minute or two. If staff still see the old version, have them refresh.

## Changing pay rules

Open `index.html` and find `PAY_RULES` near the top of the `<script>` section:

```js
{ id: "bcaba", name: "BCaBA credentialed staff", short: "BCaBA", start: 40.00, cap: null },
```

- **Starting rate:** change `start`.
- **Maximum rate:** change `cap`. Use `null` for no maximum. For example, set `cap: 55.00`
  to give BCaBA a maximum.
- **Raise options, default raise, years shown, full-time hours:** these are the other
  `PAY_RULES` fields.

To change the note at the bottom of the page, edit the text in `<p class="disclaimer">`.

## How the numbers are calculated

Each year's rate = the previous year's rate × (1 + raise %), rounded to the nearest cent.
The result is then held at the credential's maximum. This matches 319 of the 320 base
values on the spreadsheet tabs. The one mismatch is a typo on tab 1, cell L14: BCaBA
"After 2% raise" shows $40.40, but 2% of $40 gives $40.80.
