# Escape Backpack public-site draft

This is a separate site concept at `/draft/`. The existing public pages at the repository root are unchanged. Draft pages use `noindex` while they are being reviewed.

## Pages

- `index.html` — overview of all four adventures, with direct player help.
- `hiking.html` — the available game's story, facts, borrowing steps, hints, and reset links.
- `borrow.html` — a simpler borrow or future-game update request form. It still submits to the current Formspree inbox.
- `feedback.html` — a shorter, optional-rating feedback form. It still submits to the current Formspree inbox.
- `help/` — general player help. `help/hiking/` is the suggested stable QR destination for the Hiking Backpack, with `help/hiking/hints/` and `help/hiking/reset/` as direct links.

## Help-page performance

`python draft/tools/build_help.py` reads the current Hiking hint and reset pages and generates draft copies. It extracts their embedded images byte for byte into `help/hiking/media/` and loads reset photos lazily. HTML size changes from about 1.41 MB to 42 KB for hints, and 4.14 MB to 26 KB for reset. The photos still use their original image data; this reduces the initial HTML download, and reset photos load as they approach view. The script also adds keyboard operation to the reset checkboxes, restores mobile zoom in the hint companion, and disables its old Google Sheets logger in the draft copy. Re-run it after changing either original help page; do not edit the generated copies by hand.

## Forms and analytics

The draft forms retain the existing Formspree destinations. JavaScript shows a success message only after Formspree returns a successful response, and displays a retry message on failure. Native form submission remains the fallback when JavaScript is unavailable. No real submissions were sent during QA.

Cloudflare Web Analytics can count page views after it is enabled on a Pages project: https://developers.cloudflare.com/pages/how-to/web-analytics/ . `analytics.js` also contains named, non-personal events for `borrow_started`, `update_started`, `feedback_started`, `borrow_request_submitted`, `update_request_submitted`, `feedback_submitted`, `hint_companion_opened`, `hint_revealed`, `game_completed`, `reset_opened`, and `reset_completed`. These are sent through `zaraz.track()` only after Zaraz is configured on the deployed domain: https://developers.cloudflare.com/zaraz/web-api/track/ . No name, email, team name, puzzle answer, or form text is included in those analytics events. The draft does not activate Zaraz or Web Analytics locally.

## Deployment path

1. Connect the GitHub repository to Cloudflare Pages. Git integration supports branch and pull-request previews: https://developers.cloudflare.com/pages/configuration/git-integration/
2. Preview the repository root and open `/draft/` on the preview URL. The draft uses parent-level adventure artwork; it is not currently a standalone deployment output folder.
3. When approved, promote the draft pages and assets into the production output. Remove the draft banner and `noindex` tags, update page titles and social previews, and check every promoted relative link. Keep the help paths (`/help/hiking/`, `/help/hiking/hints/`, `/help/hiking/reset/`) stable once QR codes are printed. Cloudflare Pages supports redirect rules for any old public paths that need to move: https://developers.cloudflare.com/pages/configuration/redirects/
4. Enable Web Analytics and configure Zaraz event collection. Check form success and failure behavior on the preview domain before switching traffic.

## Facts to confirm before launch

- Borrowing cost or deposit, if any.
- How specifically to describe the Ottawa pickup area.
- Whether the current no-shipping policy should be stated on the new pages.
- Final wording for future-game update emails and any data-retention/privacy notice.

The draft does not invent these details. It has not been committed, pushed, or deployed.
