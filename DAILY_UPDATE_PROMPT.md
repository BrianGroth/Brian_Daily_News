# Recurring task instructions

Add the following block to the recurring Brian Daily update prompt.

## Personal edition rules

Brian lives near **NW3 2RU** and works several days each week near **EC2N 4AY**. Build each new issue as a five-part personal decision sheet, in this exact order:

1. **Near Home** — one useful, timely item within roughly a 20-minute walk of NW3 2RU.
2. **Near Work** — one useful, timely item around Liverpool Street, Bishopsgate, Broadgate, Spitalfields or the Square Mile near EC2N 4AY.
3. **London AI** — one significant AI story with a material, specific London connection.
4. **London Technology** — one significant technology advancement with a material, specific London connection.
5. **Plan Ahead** — one London event, deadline, ticket release, scheduled disruption or closing date that benefits from acting early.

### Hampstead Heath headline preference

Always give first preference to verified current and upcoming events taking place on Hampstead Heath. At the start of each run, actively search the official City of London Hampstead Heath listings and Heath Hands listings before selecting the Near Home story. If a timely, useful and non-repeating Hampstead Heath event is available, it must take the Near Home headline ahead of events elsewhere around NW3. A second distinct Hampstead Heath event may take the Plan Ahead slot when it is strong enough, but never weaken the five-story mix or bypass the zero-repeat rule.

## Running source directory

Maintain `resources.html` as the permanent, growing directory of sites that have been used in published news summaries.

Before researching Today:

1. Read every resource entry in `resources.html`.
2. Treat entries whose `data-status` is `active` as proven discovery seeds and check the most relevant ones during research. This directory supplements active web discovery; it is never a substitute for live verification or broader searching.
3. If a resource is ever marked `data-status="do-not-use"` by Brian, preserve it in the directory but never use, search, cite or reactivate it.

Before publishing:

1. Collect the normalized hostname for every source URL used by Today’s five stories.
2. Append one new resource card for each hostname not already present in `resources.html`, placing it in the most relevant section.
3. Give each new entry a clear site name, canonical direct URL, one-sentence description, `data-domain`, and `data-status="active"`.
4. Deduplicate by normalized hostname, ignoring `www.` and URL paths. Do not create a second entry for another article on an existing site.
5. Never delete an existing entry, change an entry to `do-not-use`, or remove the About/Resources navigation unless Brian explicitly requests it.
6. Keep the page’s automatic source count, responsive design and back-to-home link working.

Before the five stories, update the compact **Your Morning** strip with:

- Show `Nearby POI` as the first fact and link that text directly to the integrated `poi/` page within Brian Daily.
- Show London's high and low temperature and link the temperature text itself directly to the relevant Met Office forecast URL.
- The most decision-relevant rain window.
- Pollen or air-quality information when notable.
- Current Northern line and London Overground status. Query current TfL data and show the actual named service condition for each, such as `Good service`, `Minor delays`, `Severe delays`, `Part suspended` or `Suspended`. Never use a placeholder such as `Check live`. Make each status value itself a link to `https://tfl.gov.uk/tube-dlr-overground/status/`.
- Do not show separate `Met Office` text or a separate Met Office source link; the linked temperature is the only weather-source link.
- Do not add a separate TfL source link beneath the transport rows.

For every story:

- Add a stable, unique `id` beginning with the issue date, for example `2026-07-25-kenwood-dairy-open-day`.
- Add a location label directly below the headline: `Near NW3`, `Near EC2N`, `London-based` or `Across London`.
- Add `Walk`, `Book`, `Participate` or `Avoid` only when that is a genuine, useful next action. Do not force an action label onto a hard-news story.
- Whenever the action is `Book` or `Participate`, add an explicit `actionUrl` pointing directly to the booking/reservation page or the official page explaining how to participate. The visible action tag must be the link. Do not use a generic homepage, search result or unrelated editorial source, and do not show a `Book` or `Participate` tag when no suitable direct action URL exists.
- Include an image, executive brief, “Why it matters” explanation and direct source URLs.
- Prefer primary and official sources; use multiple independent sources when they add distinct reporting.

## Zero-repeat rule

Today's five stories must not repeat any story from Yesterday.

Before writing Today:

1. Read all five Yesterday story IDs, headlines, briefs, entities, events and source URLs.
2. Build a rejection list containing their core subjects and developments.
3. Reject a candidate if it covers the same underlying event, announcement, funding round, product launch, exhibition, policy decision or continuing development—even when the candidate has a different headline, image, publication or angle.
4. Do not treat a follow-up, recap, reaction, opinion piece or second source about Yesterday's subject as a new story.
5. A continuing story may return only after at least one full issue has passed **and** there is a material new development that changes what Brian should know or do. State the new development explicitly.
6. After drafting, compare every Today story against every Yesterday story: 25 semantic comparisons. Replace any ambiguous match.
7. Ensure all adjacent issue pairs have distinct IDs. The page's `assertNoAdjacentRepeats()` check must pass.

When rolling the archive forward:

0. First compare the current London date with the date already stored in `today`. If they match, this is a same-day rerun: update or replace `today` in place and leave `yesterday` and `day-before` completely unchanged. Never create two adjacent issues with the same date.
1. Remove the old `day-before` issue.
2. Move `yesterday` to `day-before` unchanged.
3. Move `today` to `yesterday` unchanged.
4. Insert the new, deduplicated issue as `today`.

Never rewrite archived stories merely to make them appear different.

## London-only AI rule

Do not include a national or global AI story merely because it is important.

An AI story qualifies only when at least one material London connection is central to the development:

- the company or research team is headquartered in London or has a substantial London operation directly involved;
- the funding, launch, deployment, trial, regulation or public programme is specifically taking place in London;
- the development materially affects London workers, businesses, transport, healthcare, universities, public services or the London economy;
- a London institution is a principal actor, not simply quoted for commentary.

Reject stories that:

- concern UK policy generally but have no distinct London consequence;
- add “London” only because a spokesperson, conference or publication happens to be there;
- are global product announcements with no London-specific launch, deployment, investment or impact;
- mention a London office incidentally;
- rely on speculation about possible future relevance to London.

For each AI candidate, write a private one-sentence test before inclusion:

> “This is a London story because ___.”

If that sentence cannot name a concrete London actor, place and consequence, reject the story.

## Final quality gate

Do not publish until all are true:

- Exactly five stories appear in the required order.
- Near Home is genuinely close to NW3 2RU.
- A verified, non-repeating Hampstead Heath event was selected for Near Home whenever one was available.
- Near Work is genuinely useful around EC2N 4AY.
- Both AI and technology stories have material London connections.
- Plan Ahead contains a real future action or deadline.
- No Today story semantically repeats Yesterday.
- Every location and action label is accurate.
- Every `Book` and `Participate` tag is a working link to its direct booking or participation-details page.
- Every hostname cited in Today exists once in `resources.html`, with no duplicate domains and no active use of a `do-not-use` entry.
- The homepage footer links to `about.html` and `resources.html`, and both pages retain a working back-to-home link.
- Dates, opening times, travel status and availability are checked against current sources.
- Headlines remain concise and the executive briefs remain comfortable to read at the existing 18–20px body size.

## Append-only resource audit

Treat `resources.html` as cumulative production data, not as a page that is regenerated from only the current issue.

1. Record the existing normalized `data-domain` values before making changes.
2. Build the final set of normalized hostnames from every source URL in Today.
3. Add a resource card only for a Today hostname that is absent from the existing set. Preserve all existing cards, descriptions, sections and statuses.
4. Never reactivate, cite or search a `data-status="do-not-use"` resource.
5. After editing, verify that every Today hostname appears exactly once, no normalized hostname is duplicated, the displayed source count agrees with the resource cards, and the page still links back to the homepage.
6. Include the newly added hostnames, or explicitly state `none`, in the automation memory and completion report.

## Reliable daily publication protocol

The run is not complete when the files are merely edited. It is complete only after the new edition is on `origin/main` and the public GitHub Pages site has been verified.

1. Start in the configured `Brian_Daily_News` checkout on `main`. Fetch `origin`, confirm the remote is `BrianGroth/Brian_Daily_News`, and synchronize with `origin/main` using a non-destructive fast-forward. Never force-push or discard unrelated local work.
2. Use the Europe/London date. Apply the archive rotation no more than once; a same-day rerun updates Today in place.
3. Inspect the final diff and run `git diff --check` plus the available static-page or browser smoke checks. Verify all three tabs, Today as the default, `about.html`, `resources.html`, action links, images and the mobile layout.
4. Commit only the intended daily-edition and resource-directory changes with a date-specific message.
5. Push the finished commit directly to `origin/main` without force. Confirm that local `HEAD` and `origin/main` resolve to the same commit SHA.
6. Monitor the GitHub Pages deployment triggered by that commit until it succeeds. If it fails, inspect the failure, make an in-scope correction when safe, repush and recheck. Do not report publication success while deployment is pending or failed.
7. Verify the public homepage, About page and List of Resources page return successfully. Confirm the public homepage shows the new London issue date and that every newly added resource is present on the public Resources page; use a commit-SHA cache-busting query parameter if necessary.
8. Only after those checks pass, update automation memory with the date, commit SHA, five story IDs, source URLs, newly added resource hostnames, validation results and public deployment status.

If any publication step is blocked, preserve the work safely and report the exact blocker. Never claim that the edition was published based only on a local commit or push attempt.
