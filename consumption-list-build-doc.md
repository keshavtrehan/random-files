# Save to Consumption List — Build Document & Technical Spec

*A complete reference for the "Save to Consumption List" Apple Shortcuts system: what it does, how it is built, every design decision, and every quirk discovered during construction. Written after the capture shortcut was fully built and tested working across all four input types. The cleanup/archive shortcut is designed here but not yet built.*

---

## 1. Purpose

A single share-sheet shortcut that captures anything worth reading or referencing later into one unified queue: a reminder in the **Consumption List** reminders list, with an offline PDF saved to iCloud Drive whenever there is real content to save. One capture mechanism, many input types, consistent output.

The guiding principle throughout: **the reminder is the spine; the PDF and links hang off it.** Every shared item must always produce a reminder. The offline PDF is a bonus layered on top when the content justifies it. If the PDF step ever fails, the reminder still stands.

The system is two shortcuts:

- **Capture shortcut** (built, tested): triggered from the share sheet, routes any shared item into the right handling path and creates the reminder.
- **Cleanup / archive shortcut** (designed, not built): run periodically, moves the saved PDF of any completed reminder from the active folder into an archive folder, keeping the active reading folder clean.

---

## 2. Environment & Setup

### Prerequisites (already created on device)

- **Reminders list:** Consumption List
- **iCloud Drive folder:** Reading List, containing a nested **Reading Archive** folder (the archive folder is set to *Keep Downloaded* so the cleanup shortcut can always reach it)
- **Share-sheet input types accepted:** URLs, Web Pages, Articles, Rich Text, Text, and PDF files. The shortcut's input header reads "Receive [Files and 6 more] from Share Sheet, Quick Actions, Search Result," with "If there's no input: Continue."
- **Platform:** built and used primarily on iPhone/iPad; the shortcut runs on Mac too, with one deep-link caveat documented in section 7.

### Due date convention

Reminders are due **+2 days from the moment of capture**, so items resurface. The due date is a date precision only, not a specific time of day.

---

## 3. Core Architecture

### The decision tree

Every shared item flows through a small set of ordered questions. The first match wins and the item exits down that path.

```
Shared item
   │
   ├─ Q1: Is there a URL in it?
   │        ├─ YES → URL FLOW
   │        └─ NO  → FILE FLOW  (it must be a shared PDF)
   │
   └─ Within URL FLOW:
        ├─ Q2: Is the host on the social blocklist?
        │        └─ YES → SOCIAL leaf (link-only reminder)
        │
        └─ Otherwise, attempt article extraction:
             ├─ Q3: Did we extract a substantial article (word count gate)?
             │        ├─ YES → ARTICLE leaf (PDF + rich reminder)
             │        └─ NO  → PAGE leaf (link-only reminder)
```

### Why URL is checked first (a load-bearing decision)

A shared link can look **file-shaped** to the system — when a webpage is shared, the share sheet often sends a file representation alongside the URL. A shared file, however, never carries a URL representation. Therefore asking *"is there a URL?"* first is what prevents a URL from being misrouted into the file branch. A criteria-less file filter placed first would wrongly grab shared webpages. So the top-level split is: URL present → URL flow; URL absent → it is genuinely a file.

### The reminder-as-spine principle

Every branch creates a reminder with all fields set **at creation time**. This is deliberate: there is no reliable Shortcuts action that edits a reminder after it has been created. So each branch must fully populate title, URL field, notes, and alert in one shot. We never create a bare reminder and patch it later.

---

## 4. The Capture Shortcut — Full Flow

The following is the complete built structure, in order.

### Shared preamble (runs for every input)

1. **Adjust Date:** Add 2 days to Current Date → produces the due date as a real **date object** (named **Due Date**). This must be a date object, not formatted text — see the quirk in section 8.
2. **Get URLs from Shortcut Input** → produces **Input URL**.
3. **If Input URL has any value** → enters the URL flow; otherwise falls to the file flow in the outer Otherwise.

### URL flow (inside `If Input URL has any value`)

**Link resolution and host isolation:**

- **Expand URL** (Input URL) → **Resolved URL**. Follows redirects and shorteners to the true destination.
- **Match Text** `(?<=://)[^/]+` in Resolved URL → **Host** (the bare hostname, e.g. `x.com`). Isolating the host, rather than matching the blocklist against the full URL, avoids false positives from tracking parameters like `?ref=linkedin.com`.
- **Match Text** [blocklist regex] in Host → **Blocklist Hit** (has a value only if the host is a social/crash-prone site).

**Universal title resolution via Microlink** (this is the single title source for *every* URL — see section 6 for why):

- **URL Encode** Resolved URL.
- **Get Contents of URL** `https://api.microlink.io/?url=[URL Encoded Text]` → **Microlink JSON**.
- **Get Dictionary Value** for `data` in Microlink JSON → Dictionary Value.
- **Get Dictionary Value** for `title` in Dictionary Value → **Microlink Title**.
- **Set Variable** Final Title to Microlink Title.
- **If Final Title does not have any value → Set Variable Final Title to Host.** This is the last-resort fallback: if Microlink returns nothing (outage, rate limit, an un-renderable URL), the reminder still gets the bare host rather than a blank title.

**Branch split — social vs. everything else:**

- **If Blocklist Hit has any value** → **SOCIAL leaf:**
  - Add reminder: title = Final Title, URL field = Resolved URL, Notes = empty, Alert = Due Date.
  - No PDF, no extraction. Social posts get a descriptive title (via Microlink) and the live link, nothing more.

- **Otherwise** (non-social host):
  - **Get Article using Safari Reader** (Resolved URL) → **Article**. This action is crash-prone (see section 8) and is safe here only because blocklisted hosts have already exited above.
  - **Count** Words in Article's **Body** → Count.
  - **If Count is greater than 200** → **ARTICLE leaf** (see below).
  - **Otherwise** → **PAGE leaf:** Add reminder: title = Final Title, URL field = Resolved URL, Notes = empty, Alert = Due Date. Homepages, dashboards, and thin pages land here.

**ARTICLE leaf (inside `If Count is greater than 200`):**

- **Make PDF** from Article's **Body** (rich text fed directly — see section 8) → **Article PDF**.
- **Replace Text** `[/:?*"<>\|\\]` → `-` in Final Title (sanitize illegal filename characters) → **Clean name**.
- **Format Date** Current Date, custom format `yyyy-MM-dd-HHmm` → **Format date**.
- **Combine Text** [Clean name] and [Format date] with a `-` separator → **Final Filename**.
- **Save File** Article PDF to Reading List, Subpath `[Final Filename].pdf`, Ask Where to Save off, Overwrite off.
- **URL Encode** `[Final Filename].pdf` → Encoded Filename.
- **Text** (Deep Link): `shareddocuments:///private/var/mobile/Library/Mobile%20Documents/com~apple~CloudDocs/Reading%20List/[Encoded Filename]` → **Deep Link**.
- **Text** (Article Notes): line 1 `[Final Filename].pdf`, line 2 `[Resolved URL]` → **Article Notes**.
- Add reminder: title = Final Title, **URL field = Deep Link** (tapping the reminder opens the offline PDF), Notes = Article Notes, Alert = Due Date.

### File flow (the outer Otherwise — no URL, so it's a shared PDF)

- **Filter Files** (Shortcut Input, no filter criteria) → **Shared File**. `Get Files from Input` does not exist; Filter Files is how file detection is done. No criteria are needed because URLs already exited via the If branch, so only true files reach here.
- **Get Name** of Shared File, Web Page Title off → Name.
- **Replace Text** `\.pdf$` → empty in Name (strip extension).
- **Replace Text** `[/:?*"<>\|\\]` → `-` (sanitize) → **File Clean Name**.
- **Format Date** Current Date, `yyyy-MM-dd-HHmm` → **File Timestamp**.
- **Combine Text** [File Clean Name] and [File Timestamp] with `-` → **File Final Name**.
- **Save File** Shared File to Reading List, Subpath `[File Final Name].pdf`, Ask Where to Save off, Overwrite off.
- **URL Encode** `[File Final Name].pdf` → Encoded.
- **Text** (File Deep Link): `shareddocuments://...Reading%20List/[Encoded]` → **File Deep Link**.
- **Text** (File Notes): `[File Final Name].pdf` → **File Notes**.
- Add reminder: title = File Final Name, **URL field = File Deep Link**, Notes = File Notes, Alert = Due Date.

---

## 5. Reminder Field Logic (by case)

| Case | Title | URL field | Notes | PDF saved? |
|---|---|---|---|---|
| Social (blocklisted host) | Final Title (Microlink) | Resolved URL (live source) | empty | No |
| Ordinary web page | Final Title (Microlink) | Resolved URL (live source) | empty | No |
| Article | Final Title (Microlink) | **Deep Link** (opens offline PDF) | line 1 `filename.pdf`, line 2 source URL | Yes |
| Shared PDF / Books | File Final Name | **Deep Link** (opens offline PDF) | line 1 `filename.pdf` | Yes (the copy) |

Notes on the field logic:

- For the two link-only cases, the **URL field holds the live source** because that is the thing you most often want to reopen, and Reminders renders the URL field as the tappable link.
- For the two PDF cases, the **URL field holds the deep link** so that tapping the reminder opens the offline copy directly. The article's live source URL is preserved on **Notes line 2** instead (a shared PDF has no live source, so its Notes has only line 1).
- **Notes line 1 is always `filename.pdf`** when a file exists. This is the contract the cleanup shortcut relies on: it reads line 1 to find the file to archive. **Empty Notes means there is no file to archive** — the cleanup shortcut skips those.
- Reminders titles are **plain text**; there is no rich hyperlinking on the title itself. The "tappable link" on a reminder is always the URL field.

---

## 6. The Title Resolution System (the biggest evolution)

Title resolution went through three generations before settling. This is worth recording in full because the final design is counterintuitive and the reasons matter.

### Generation 1 — regex on raw HTML

Original approach: fetch the page HTML with Get Contents of URL, extract `<title>` with `(?<=<title>)[^<]+`. This works for cooperative sites but fails for two large categories:

- **Social sites** (X, Instagram) serve almost no HTML to a bare fetch — the content is JavaScript-rendered, so the `<title>` tag is missing, generic, or behind a login wall.
- **Login-gated sites** (Reddit, LinkedIn) also return login shells to a bare, logged-out fetch.

### Generation 2 — og:title fallback tier

Added an Open Graph fallback: if the plain `<title>` came back empty, try `(?<=og:title" content=")[^"]+`, then fall back to the bare host. This helped marginally but was fragile — X strips og tags for logged-out fetches, Reddit/LinkedIn/Instagram largely refused. In testing, reddit, instagram, linkedin, and X **all** fell through to the bare host. The regex was never the problem: **there was nothing in the fetched response to match.**

### The realization — why WhatsApp gets titles and we don't

WhatsApp (and Slack, Telegram, etc.) get rich link previews because they perform the fetch **server-side**, from a datacenter IP, with an allowlisted crawler user-agent. Social sites *choose* to serve clean Open Graph tags to those recognized crawlers because previews are free distribution. A bare fetch from an iPhone, with a generic user-agent and a residential IP, gets the stripped, logged-out shell instead. This is not a Shortcuts limitation you can configure around — Shortcuts has no way to render JavaScript, and there is no "Mozilla API" or Reader-library trick that helps, because those also need real HTML.

### Generation 3 — Microlink, universally (the final design)

**Microlink** ([api.microlink.io](https://api.microlink.io)) is a hosted service that runs a real headless Chrome server-side, executes JavaScript, rotates proxies, and normalizes Open Graph / Twitter Cards / JSON-LD / HTML into one JSON response. Calling `https://api.microlink.io/?url=<url>` returns `data.title` (and `data.description`, etc.). Free tier: 50 requests/day, no login, no API key.

The decisive architectural move was to **use Microlink for every URL, not just social ones.** Because a homepage like `demandcurve.com` also failed the raw `<title>` fetch, the fragile regex tiers were replaced entirely. Microlink became the single title source, feeding **Final Title** for all URL paths, with the bare host as the only fallback. All of Generation 1 and 2 machinery was deleted.

**Trade-offs accepted with this decision:**

- Microlink's 50 requests/day free cap is now spent on every URL capture, not just social. For personal share-sheet volume this is comfortable, but exceeding it degrades titles to the host for the rest of the day.
- Every URL capture now depends on one network call. A Microlink outage degrades *all* URL titles to host — but reminders are still created, so it degrades gracefully rather than failing.
- The article and file branches are untouched by Microlink and have no such dependency.

---

## 7. Deep Linking to the Offline PDF

To make a reminder open its saved PDF directly in the Files app, the shortcut builds a `shareddocuments://` URL manually. `Get Link to File` was rejected because it produces a **public iCloud web link**, which is not what we want — we want a local Files-app deep link.

**The verified prefix:**

```
shareddocuments:///private/var/mobile/Library/Mobile%20Documents/com~apple~CloudDocs/Reading%20List/
```

The URL-encoded filename (including its `.pdf`) is appended to this prefix. The correct construction is: **URL Encode the filename *with* its `.pdf` extension, then append the encoded result to the prefix — and add no further `.pdf`.** This was the source of a stubborn double-extension bug (section 8).

**Platform limitation (accepted as "Option A"):** the `shareddocuments://` scheme and the `/private/var/mobile/...` path are **iOS/iPadOS-only**. On macOS, iCloud Drive lives at a different path (`~/Library/Mobile Documents/...`) and `shareddocuments://` is not a registered scheme, so the deep link is not tappable on Mac. The reminder, title, and PDF-saving all work cross-platform; only the tap-to-open-PDF link is iOS-bound. A device-detection branch to build a Mac-appropriate `file://` link was considered and deferred, since capture and review happen primarily on iPhone. On Mac the PDF is still reachable by opening the Reading List folder manually.

---

## 8. Issues, Bugs & Hard-Won Constraints

These were discovered through real device testing. They are recorded so they are never re-learned.

### Non-existent or misleading actions

- **`Get Files from Input` does not exist.** File detection uses **Filter Files**.
- **`Get Details of Webpage` errors on a URL string** ("couldn't convert from URL to Safari Web Page"). Redirects are resolved with **Expand URL**; page data is obtained via **Get Contents of URL** + **Match Text**.
- **`Get Name` has a "Web Page Title" toggle, not an "Include Extension" boolean.** With it off, the filename comes *with* its extension, so `.pdf` must be stripped afterward with a regex Replace (`\.pdf$` → empty).
- Conversely, the Shortcuts action list *does* contain some actions we initially assumed absent — **Add Row to Table** (Numbers) and **Append to Text File** both exist. The lesson: verify action existence on-device before building on assumptions in either direction.

### Crash and error traps

- **`Get Article using Safari Reader` hard-crashes on some pages** (notably X/Twitter) with `readerExtractorError Domain error 2`. Shortcuts has **no try/catch**, so a single crash kills the entire run. This is why the domain **blocklist guard** exists and runs *before* any article extraction: blocklisted hosts skip Safari Reader entirely.
- **The reminder alert field requires a real date object.** `Format Date` outputs **text**, which the alert field rejects ("alert time provided was invalid"). The due date must come straight from **Adjust Date**, which outputs a date object.
- **An article's `Body` is rich text.** It must be fed **directly** into Make PDF. Routing it through a Text action first flattens the formatting.

### Routing traps

- **URL must be checked before file.** A shared webpage sends a file-shaped representation, so a criteria-less Filter Files placed first wrongly grabs URLs. A shared PDF carries no URL representation. Hence: check `Get URLs from Input` first; value present → link; empty → file. A shared URL must never reach the file branch.
- **No reliable action edits a reminder after creation.** Every branch sets all reminder fields at creation time; reminders are never patched later.

### The article over-triggering bug (and the word-count gate)

Early on, article detection tested whether the extracted article's **Name has any value**. This was too loose: Safari Reader extracts *something* from marketing homepages (hero/heading text), so a homepage like `demandcurve.com` passed the gate and wrongly produced a PDF. The fix was to gate on **word count of the article Body** instead — `Count Words in Body`, then `If Count is greater than 200`. Real articles clear the threshold; homepages and dashboards fall short and route to the link-only PAGE leaf. The threshold (200) is tunable: lower it (~120) if a genuinely short article slips into link-only; raise it (~300) if a homepage still sneaks through.

### The recurring "wrong Get property" trap

Several times, an `If` condition or a Set Variable pointed at the correct variable but read the **wrong property** off it — defaulting to `Text`, `File Size`, or `Name` when a different property was intended. Symptoms: a title test that always passed, or a filename built from a PDF's generic "PDF document" name. The fix each time was to tap the token and correct the **Get** dropdown. This is the single most common source of subtle bugs in this build; always verify the Get property, not just the variable.

### The recurring "with World" placeholder trap

A fresh Replace Text action ships with placeholder values: "Replace Hello with World in Text." When the replacement should be *empty* (stripping an extension) or a *specific character* (sanitizing), the leftover "World" placeholder silently corrupts the output. Multiple bugs traced to an un-cleared "World." Always clear all three tokens of a new Replace Text.

### The double `.pdf.pdf` deep-link bug

The saved file on disk was correct (one `.pdf`), but the reminder's deep link pointed at `filename.pdf.pdf`, so tapping it failed. Root cause was twofold: (1) the deep-link Text action had a literal `.pdf` typed after the already-encoded filename token, and (2) testing was being done against **stale reminders** created before edits, which masked whether fixes had taken. Resolution: URL-encode the filename *with* `.pdf` exactly once, add no further `.pdf` in the deep-link Text, and delete old test reminders before re-testing. A temporary **Quick Look** on the filename variable was used to read the actual string flowing through and end the guessing.

### The `2026-2026` cosmetic artifact

Saved filenames sometimes showed a doubled year (e.g. `Resume - Keshav Trehan 2026-2026-06-30-2209`). This is not a bug: the original file was named `...2026.pdf`, and the timestamp `2026-06-30-...` also begins with the year. Cosmetic only; the filename is unique and valid.

---

## 9. Shortcuts Environment Quirks (general)

- **No try/catch, no error handling.** Any action that errors kills the whole run. This is why crash-prone actions are guarded upstream rather than caught downstream.
- **New actions append to the bottom** of the shortcut, then must be dragged up into the correct branch. Building inside a nested branch always involves an add-then-drag.
- **Variable naming happens on insertion, not creation.** An action's output variable gets its name when you insert it into a *later* action and rename the inserted token — not at the moment the producing action runs. To name a variable at the point of creation (for clarity), a throwaway **Text** action is used as a holder: insert the variable, rename it there, then delete the temp later. The name binds to the **producing action**, so deleting the temp holder afterward is safe and does not lose the name.
- **`Set Variable` cannot originate a literal string.** Its "to" field only accepts an existing variable/token. To set a variable to a fixed word, a **Text** action supplies the literal, which Set Variable then captures. This is why a Text action is unavoidable wherever a hardcoded label is needed.
- **The editor does not fold blocks visually** — everything renders expanded. "Collapsing" only ever means simplifying the logic (fewer actions), never a UI fold.
- **Combine Text separator:** using the built-in "Combine with → Custom `-`" separator produces `A-B` cleanly. Typing a literal `-` between tokens *and* using a custom separator would double it.

---

## 10. Modules & External Dependencies

| Module | Role | Notes |
|---|---|---|
| **Apple Reminders** (Consumption List) | The queue / spine | One reminder per captured item, always created |
| **iCloud Drive** (Reading List + Reading Archive) | Offline PDF storage | Archive folder set to Keep Downloaded |
| **Safari Reader** (`Get Article using Safari Reader`) | Article extraction | Crash-prone; guarded by blocklist; gated by word count |
| **Microlink API** (`api.microlink.io`) | Universal title resolution | Free tier 50 req/day, no key; headless Chrome server-side |
| **`shareddocuments://` scheme** | Reminder → offline PDF deep link | iOS/iPadOS only |
| **Make PDF** | Article body → offline PDF | Fed rich-text Body directly |

---

## 11. Key Architecture Decisions (summary)

1. **URL-first routing.** URL detection is the outer branch; file detection is the fallback. Prevents shared webpages (which look file-shaped) from being misrouted.
2. **Reminder as the constant, PDF as the bonus.** Every path creates a reminder with all fields set at creation. PDF failures never block the reminder.
3. **Microlink as the universal, single title source.** Replaced three fragile regex tiers with one reliable server-side call, accepting a daily rate cap and a network dependency in exchange for correct titles on every URL type.
4. **Blocklist guard before extraction.** Crash-prone Safari Reader is never reached for social/crash-prone hosts, because Shortcuts has no try/catch.
5. **Word-count gate for "is this an article?"** Body length > 200 words, not mere presence of an extracted name — because Reader over-extracts on homepages.
6. **Timestamped filenames for uniqueness.** `yyyy-MM-dd-HHmm` appended to a sanitized name; no de-duplication logic needed.
7. **Manual `shareddocuments://` deep link, iOS-only, accepted.** Chosen over the public-web-link alternative; Mac tap-through deferred.
8. **All reminder fields at creation time.** No post-creation editing, since no reliable edit action exists.

---

## 12. Reusable Values (verified / working)

- **Files deep-link prefix:**
  `shareddocuments:///private/var/mobile/Library/Mobile%20Documents/com~apple~CloudDocs/Reading%20List/`
- **Host isolation regex** (Match Text on Resolved URL, Case Sensitive off): `(?<=://)[^/]+`
- **Social blocklist regex** (Match Text on Host, Case Sensitive off):
  `x\.com|twitter\.com|instagram\.com|facebook\.com|linkedin\.com|reddit\.com|youtube\.com|youtu\.be|tiktok\.com|threads\.net`
- **Filename sanitize regex** (Replace Text, regex on): `[/:?*"<>\|\\]` → `-`
- **Strip extension regex** (Replace Text, regex on): `\.pdf$` → empty
- **Timestamp format** (Format Date, Custom): `yyyy-MM-dd-HHmm`
- **Microlink endpoint:** `https://api.microlink.io/?url=[URL Encoded Text]`; title is at `data` → `title`
- **Article gate:** `Count Words in [Article → Body]`, then `If Count is greater than 200`
- **Filename assembly:** Combine [sanitized name] and [timestamp], "Combine with" = Custom `-`

---

## 13. The Cleanup / Archive Shortcut (designed, not yet built)

A **separate** shortcut, run manually and periodically. It finds completed reminders in Consumption List, reads each reminder's Notes line 1 to identify the saved file, and moves that file from Reading List into Reading Archive. Reminders with empty Notes (link-only captures) have no file and are skipped.

### Trigger model

Built as a **manual cleanup shortcut** run periodically (or on a schedule), not an on-complete automation — Reminders exposes no reliable "when a reminder is completed" trigger to Shortcuts automations.

### Folder structure

- Source: `Reading List/[filename]`
- Destination: `Reading List/Reading Archive/[filename]` (Reading Archive is nested inside Reading List, Keep Downloaded on)

### Intended flow

```
1. Find Reminders
     List is Consumption List, is Completed is true
     → completed reminders

2. Repeat with Each (completed reminder)
     a. Get Notes from the reminder (Repeat Item)
     b. Split Notes by New Lines → take the First Item = filename ("...pdf")
     c. If that first line has a value:              (skip link-only reminders)
          d. Get the file at  Reading List/[filename]
          e. Move it to       Reading List/Reading Archive/[filename]
             (via a native Move action if one exists, else
              Save-to-Archive + Delete-original)
     End If
   End Repeat
```

### Open items to resolve before building

- **Move vs. Save+Delete:** confirm on-device whether a native Move File action exists; if not, Save the file into Reading Archive then delete the original.
- **Filename contract:** relies entirely on Notes line 1 being exactly `filename.pdf`. This contract is honored by both the article and file branches of the capture shortcut. Any change to Notes formatting must preserve line 1.
- **Completed-reminder cleanup:** decide whether the cleanup shortcut should also delete/clear the completed reminders after archiving their files, or leave them checked off.

---

## 14. Deferred Items & Future Enhancements

- **CSV / run logging.** A `consumption-log.csv` in iCloud, one row per run (timestamp, branch, title, URL, filename), appended via the native **Append to Text File** action for troubleshooting. A single reusable **Branch** variable — initialized once near the top and overwritten per path (`Social` / `Article` / `Page` / `PDF`) — would supply both a log column and, optionally, a `[Branch]` prefix tag on reminder titles. Designed but parked.
- **Branch prefix tags on reminder titles** (e.g. `[Article] …`, `[Social] …`) — tied to the Branch variable above; parked with logging.
- **Full social-body capture** via FxTwitter / vxTwitter (server-side tweet-text JSON). Microlink's title is enough for now; full tweet bodies were deferred. X-only; does nothing for Instagram.
- **Mac deep links.** Device detection to build a `file://` path on macOS so tap-through works there too. Deferred (Option A: iOS-only accepted).
- **Email newsletter capture.** Deferred.
- **No-title fallback.** A page with literally no title anywhere still resolves to the host via the fallback, so this is largely handled, but a dedicated fallback string could be added.

---

## 15. Current Status

- **Capture shortcut:** complete and tested working across all four input types — social links (Microlink title, link-only), articles (word-count gated, PDF saved, deep-link reminder), ordinary pages (link-only), and shared PDFs (copied, deep-link reminder). The double-`.pdf` deep-link bug is resolved; deep links open the offline PDF on iOS.
- **Cleanup / archive shortcut:** designed (section 13), not yet built.
- **Logging + branch tags:** designed, parked.
