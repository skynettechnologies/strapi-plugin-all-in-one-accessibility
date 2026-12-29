# Changelog

## 1.1.7 - 2026-12-29

### Changed

- README: the supported Strapi versions are now exact (5.55.1 or later, tested on 5.55.1 and 5.68.0).
- README: the demo link opens the Skynet Technologies website, which runs the widget.
- README: corrected wrong, misspelled and duplicate names in the list of supported languages.
- Change log: added the release date of every version. It now ships in the npm package.

### Removed

- 15 unused files: the old stylesheets in `assets/css` and 10 images in `assets/images`.

## 1.1.6 - 2026-12-03

Synced with the latest All in One Accessibility reference (3 December 2026).

### Changed

- Expired paid plans show a **Renew Plan** button instead of "Upgrade to Paid Plan", on the upgrade
  banner and on the locked Paid Features and Accessibility Score tabs. It opens the admin's dashboard
  signed in (the same sign-in link as the paid plan's Dashboard button), where the plan is renewed.
  The expired texts now say to renew: "Renew your plan to unlock 100+ Premium Accessibility Features
  again", "Renew from your dashboard" under the button, and "Renew it to view all 100+ features
  again" on the locks. Free plans keep "Upgrade to Paid Plan".
- Icon size for desktop: the presets are drawn at the widget's own sizes (Big 75, Medium 65,
  Default 55, Small 45, Extra small 35 px) and show their size in px under the name.
- Switching on "Set an exact size in pixels" with an empty exact size fills it with the selected
  preset's size in px.

### Fixed

- Web Pages Scanned showed the scanned pages out of the selected pages (10 / 10). It now shows them
  out of all the website's pages (10 / 37), as the dashboard and the PDF report do.
- Alt Text Remediated also counted images that already had an alt text. It now counts the images
  given an alt text or marked decorative, out of those plus the images still missing one, as the
  dashboard does.
- An exact icon size saved below 24 px, including the API's default of 20 px for a new website, now
  loads as 24 px instead of failing the 24 - 150 px check on Save. A size above 150 px loads as
  150 px; an empty or 0 size stays empty.

## 1.1.5 - 2026-12-02

Synced with the latest All in One Accessibility reference.

### Changed

- One API call fewer: `widget-settings` now returns the widget position for mobile itself, so the
  widget's own settings endpoint (`freeada.skynettechnologies.com`) is no longer called. The Strapi
  server no longer needs to reach that host.
- Dashboard button: the dashboard sign-in link is asked for only when the button is clicked, on every
  click, and no longer when the page loads.
- The free plan texts now say 100+ premium features (was 90+).

### Fixed

- Expired paid plans no longer show the paid features. `widget-settings` keeps `is_free_widget = 0`
  after a paid plan expires; the server now asks `check-website` and adds `plan_expired`. An expired
  plan is shown like the free plan (Paid Features and Accessibility Score locked, Paid Features not
  saved), with "Paid plan expired" texts on the banner (amber dot, no free trial line) and on the locks.
- Exact position direction after a refresh: now uses the reference's own rule (same results as 1.1.4).

## 1.1.4 - 2026-11-30

### Fixed

- Exact position set to "To the left" or "To the top" with 0 px showed "To the right" / "To the bottom"
  after a reload, and saving again moved the widget to the right / bottom. The API stores the unused
  side as null and 0 px as 0; a side that holds 0 while the other side is empty now loads as the chosen
  side. Applies to the desktop position and the widget position for mobile. Offsets above 0 load as before.

## 1.1.3 - 2026-11-24

### Changed

- Exact position (desktop and mobile): 0 - 500 px (was 0 - 250 px). The fields, the
  "permitted values" hints and the validation messages all follow the new range.
- Exact icon size: 24 - 150 px (was 20 - 150 px).
- README updated to the latest Free master README template (v26.10.27): "Free vs Paid" instead of
  "Free vs Pro", updated paid-app language counts, American Sign Language added to the paid features,
  Instant Live Site Translations: 160+ languages.

## 1.1.2 - 2026-11-23

### Fixed

- Installing the plugin in a Strapi 5 project failed with `ERESOLVE unable to resolve dependency tree`:
  the plugin required React 19 and React Router 7, but Strapi 5 uses React 18 and React Router 6.
  `peerDependencies` now list only what the plugin imports, with Strapi's ranges:
  `@strapi/strapi` `^5.55.1`, `react` `^18.0.0`, `react-router-dom` `^6.0.0`, `styled-components` `^6.0.0`.
  `@strapi/design-system`, `@strapi/icons`, `react-dom` and `react-intl` are no longer peers (never imported).
- The plugin is now built and tested against React 18.3 and React Router 6.30 (`devDependencies`),
  the versions Strapi installs, instead of React 19 and React Router 7.

## 1.1.1 - 2026-11-19

Synced with the latest All in One Accessibility reference.

### Added

- Save checks every field before it stops: color, exact position, exact icon size and, on a paid
  plan, the Paid Features fields are all marked in red at the same time. The page goes to the first
  problem (Appearance Design first) and shows one toast: the problem's own, or "Check the fields
  marked in red" listing them all.
- Exact icon size: empty or outside 20 - 150 px shows "Enter an exact icon size from 20 to 150 px."
  in red under the field.
- "Upgrade to Paid Plan" links (banner and the paid tab locks) carry the website, the signed-in
  admin's email (only a valid one) and first / last name, so the trial form is filled in.

### Changed

- Registration sends the widget icon defaults for a new website: icon type 1, Medium icon size on
  desktop and mobile (`aioa_icon_type`, `aioa_icon_size`, `aioa_icon_size_mb`).
- The `/config` admin route also returns the signed-in admin's first name, last name and email
  (used only for the "Upgrade to Paid Plan" links).
- Save validation now checks the exact position before the exact icon size, as in the reference.

## 1.1.0 - 2026-11-14

Rebuilt the settings page from the new All in One Accessibility reference (README Version 26.10.27).

### Added

- Plugin server part (`server/src`) with five admin-only routes (`admin::isAuthenticatedAdmin`):
  config, widget settings, registration, dashboard link and scan details. Skynet calls now run on
  the Strapi server with the required `User-Agent`, and the dashboard sign-in link's `api_key`
  never reaches the browser.
- `websiteUrl` plugin option (or `AIOA_WEBSITE_URL`) for headless setups where the admin panel is
  not on the website's domain.
- Three tabs: Appearance Design, Paid Features and Accessibility Score. The order follows the plan,
  and the paid tabs are locked and blurred on the free plan. The last picked tab is remembered.
- Paid plan banner with a Dashboard button that opens the signed-in dashboard.
- Paid Features: widget position for mobile (presets or exact offsets, including Center),
  custom accessibility statement and report-a-problem links, External Link Navigation and
  open/close sound switches.
- Accessibility Score: score ring, violations and alt text remediated, pages scanned, last scan
  date and PDF report, or "Scanning in progress".
- Widget color picker with presets, Reset and a live preview; widget size outlines; a 3 x 3
  position grid with a mini website preview; icon size previews at their real size.
- Unsaved changes indicator in a sticky save bar.
- Exact position (desktop and mobile): both values are required while it is on. An empty field is
  never saved as 0: "Position missing" / "Mobile position missing", the field turns red and gets
  the focus.

### Changed

- Registration: the settings load first and never register anything. A new website is registered
  once, after an EU check (ipapi.co), with the signed-in Strapi admin's name and email and
  platform "Strapi". It is never sent twice within 10 minutes.
- Middle positions are saved as `middle_left` / `middle_right`. Older `middel_*` values still load.
- Colors are saved as uppercase `#RRGGBB`. Offsets and sizes accept whole pixels only.
- Accessibility Score: Alt Text Remediated comes from `check-website`'s `alt_count` (asked only when
  the scanner has results): fixed = decorative + update alt text + other images, total = fixed +
  missing alt tag; 0 / 0 when there are no counts. The score shows 0 - 99 (100 is shown as 99).
- The accessibility widget is no longer loaded inside the Strapi admin panel.
- README rebuilt from the Free master README template (v26.10.27).
- Built and tested against Strapi 5.62.0 (`devDependencies`). Supported Strapi versions are unchanged (`peerDependencies` `^5.55.1`).

### Removed

- `admin/src/pages/aioaStyles.js` (replaced by `admin/src/aioa/styles.js`) and the dark logo file
  (the header logo is now inline SVG).

## 1.0.36 - 2026-10-02

Synced the settings page with the latest All in One Accessibility reference implementation.

### Added

- Free Plan upgrade banner, shown only when the API reports `is_free_widget = 1`.
- "It only works on desktop view." hint for widget size, and the post-save note about cache delays.
- Hex colour validation and custom icon size validation (20–150px) at save time.
- Native Strapi notifications for success/error and a loading state while settings load.

### Fixed

- Menu link pointed to `plugins/<component source>` instead of `plugins/all-in-one-accessibility`.
- Translations never loaded (`registerTrads` passed an object to `getTranslation`).
- Vertical custom offset always saved as `top` (Y direction read from the X select).
- Custom position direction selects were frozen (value/option mismatch, no `onChange`).
- Middle positions sent `middle_left/right`; the API expects `middel_left/right`.
- Custom size input clamped on every keystroke, so values like 35 could not be typed.
- Pressing Enter in a field reloaded the admin page.
- Icon type / size pickers were hidden until the site was registered.
- Accessibility widget script was appended again on every visit to the plugin page.
- `jsconfig.json` used the classic JSX runtime although the build uses the automatic one.

### Changed

- Simplified API flow to match the reference: fetch settings → register if unknown → retry once
  (the `get-autologin-link` call was removed).
- Registration uses the logged-in admin's name and email.
- Styles ship with the plugin, scoped to the settings page; the remote global stylesheet
  (which also restyled the Strapi admin) is no longer loaded.
- Removed `react-bootstrap`, `bootstrap` and `prop-types`; removed build tools from `peerDependencies`.
- Replaced ~1,400 lines of duplicated markup/switch statements with data-driven rendering.