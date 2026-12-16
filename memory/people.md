# People

People mentioned in our work — teammates, clients, stakeholders, contacts.
One entry per person. Update when roles, relationships, or context change.

<!--
Format:
## <Name>
- Role / relationship:
- Context: where they came up, what they care about
- Notes:
-->

## Rashad Mahmood
- Role / relationship: President / business owner of Konnect Yatra (the client). The cPanel hosting account is his (`rashad`, /home/rashad); he is also the admin user in the app.
- Context: Appears as `MAIL_FROM_NAME` in mail config; the homepage has an audio message "from the President" (the section redesigned 2026-06-16). He supplies source data himself (the airport pricing sheet, the gurdwara master list).
- Notes: Public contact — rm@konnectyatra.org, +1 (718) 908-9464. **Address (confirmed final by the user 2026-08-17): `148-36 Guy R Brewers Blvd. Suit #202A, Jamaica, NY 11434, USA`** — write it exactly like that, "Brewers" plural and "Suit #202A", because the site header, Contact page and `config/schema.php` must stay byte-identical for NAP/Google Business Profile matching. An earlier note here said 18502 Hillside Avenue, NY 11432; that is wrong, superseded.
- **He is the admin login.** `users` id **1**, `konnectus.inc@gmail.com`, `role = 'admin'` — the
  **only** row that can reach `/admin/*`, because `App\Http\Middleware\Admin` requires
  `currentuser() === 'admin'` exactly. Two junk signups, `adminxp@gmail.com` and
  `adminexp@gmail.com`, carry `role = '1'` and are locked out by that same check; the user was
  told about them 2026-08-21 and has not asked for them to be removed.
  **Forgotten admin password:** `/admin_login` has no reset link. On live, set it from cPanel →
  Terminal with `php artisan tinker` (`Hash::make` on the `role = 'admin'` user). Never write the
  password into the repo.
- **Travels with the group as Chief Organizer.** On the Gurpurab November 2026 trip he is Yatri
  **#20** (season 8) and his Yatri ID carries the title "Chief Organizer" (`yatri_ids.role`). He
  appears on the hotel check-in lists too (Room 9 with Parminder Singh in the office's Excel).
- **Works in the field:** he drives to gurdwaras and updates their details in person (phones, office-bearers, photos). The admin Address Book was built for this — phone-first, GPS-ranked. Assume mobile use and one-handed taps for anything aimed at him. See [[konnectyatra-address-book]].
- **Wants to self-serve:** where a value is his to supply (office coordinates, opening hours, social
  profile links), he expects a field in the admin rather than asking a developer — see
  [[settings-belong-in-admin]]. Admin → SEO Settings → Business Details was built for this on
  2026-08-17.
- **Social presence (as of 2026-08-17):** Facebook and Instagram only —
  `https://www.facebook.com/share/15D6rJA1H5/` and `https://www.instagram.com/konnect.yatra/`,
  both set in Admin → Settings → Integrations and now published as `sameAs`. **No X/Twitter or
  LinkedIn account exists**, so don't treat those empty fields as an oversight. The Facebook value
  is a `/share/` link rather than the page's permanent vanity URL — weaker as a `sameAs` signal and
  worth swapping if he can supply the canonical one.
- **Second contact address, unresolved (2026-08-20):** the printed Konnect.US Yatri Application
  gives his contact as **`konnectus.inc@gmail.com`**, while the site and all booking notifications
  use `rm@konnectyatra.org` (hardcoded in `BookingMailer::ADMIN_EMAIL`). Both are his. **Do not
  swap one for the other without asking** — which address the site should publish is still an open
  question put to him. Same form gives the phone as +1 718-908-9464, which matches.
- **Sends work as a printed form, not a spec:** the Yatri Application PDF (letterhead
  "KONNECT.US, INC. — Explore and Discover the Globe", DBA Konnect Yatra USA; version stamped
  "Updated: August 17, 2026") is the real source of truth for what the booking flow must collect
  and what the terms say. Treat a new revision of it as a change request, and diff it against the
  web form rather than assuming it only adds things — the 2026-08-17 revision changed the Wagah
  luggage fee from $35 to $25 and the price-guarantee window from 3 months to 10 weeks, both of
  which contradicted copy already live on the site.
- **How he specifies changes:** sends a screenshot of the live page plus a typed list of the fields/labels he wants, in his own line grouping (e.g. `Telephone:   Email:` on one line = put them side by side). Treat the grouping as the layout spec. His lists are not always exhaustive — the 2026-08-10 popup list silently dropped an existing field — so check what's in the current form but missing from his list and raise it rather than deleting it.
- **Or, for corrections to an existing document: a hand-annotated photo** — strikethroughs, carets
  inserting a word, circled text, arrows — with no typed list at all (first seen 2026-08-24, Quick
  Yatri page 2). Read the markup as a set of concrete edits and confirm them back in plain English
  before touching a file (see the "list corrections before editing" entry in `preferences.md`) —
  one mark that session (a pen line trailing near the "Disclaimer & Copyright" heading) was
  genuinely ambiguous, and asking first rather than guessing turned out to be the right call.

## Asghar (AsgharSHAH)
- Role / relationship: Developer building/maintaining KonnectYatra. The person I work with directly.
- Context: git user `AsgharSHAH <asghar786@hotmail.com>`; contact asghar786@gmail.com.
- Notes: Works on Windows + XAMPP locally; deploys to Rashad's cPanel host.
- **Refines a change over several short messages while I am still working.** On 2026-08-31 one
  Quick Yatri field arrived as five messages in a row: add a receipt number → make it 6 digits →
  now handle partial payments, up to 3 receipts → you can tighten the bullets → you can shrink the
  QR 10-15% → use "R#" not "#" → there is space after Check, add Check # and compact the Date.
  Each was a genuine refinement, not a correction. Expect the shape of a footer/layout request to
  keep moving, and prefer a design that has somewhere to grow over one that spends every pixel on
  the first ask.
- **Grants explicit budget when he wants something to fit, and the budget is a ceiling, not a
  target.** "you can reduce the space between the bullets points as well", "you are allow to reduce
  the size of QR Code max 10 to 15%". Measure what the change actually needs and spend the minimum
  — on 2026-08-31 a sweep showed 6.4% of the QR was enough where 15% was allowed, and the smaller
  cut left a better-scanning code. Report back what was actually spent against what was offered.
