# Ovi LiveCheck

**Same journey. Preview and live. See what changed before customers do.**

Ovi LiveCheck is a local-first open-source tool for comparing an owner-authorized preview URL with its live counterpart. A local Playwright runner opens the same URL paths at desktop and mobile sizes, records screenshots, visible page text, links/buttons and layout overflow, then creates a portable JSON report. The browser runner does not submit forms, click purchase actions, crawl links, discover hosts, or attempt security testing.

## Quick start

1. Install Node.js 20 or newer.
2. Run `npm install` then `npx playwright install chromium`.
3. Run `npm start` and open `http://127.0.0.1:4173`.
4. Choose **Run a real comparison** to open the local runner guide, then run:

```sh
npm run check:journey -- --preview https://preview.example.com --live https://www.example.com --path / --path /contact
```

The tool uses visible Chromium and checks only paths you supply on both origins. Only enter URLs you own or have permission to test. Runs are local. Screenshot files, a side-by-side HTML report and JSON report are written under `reports/`; open the HTML report or import the JSON in the dashboard to review it. Nothing uploads automatically.

## Demo

The dashboard includes a clearly-labelled **sample report**. It is illustrative, not a live scan. It demonstrates how a changed hero message, missing call-to-action and mobile overflow appear in a comparison. Resetting the demo replaces only this browser's local demo history.

## Report format

Schema version 1 includes run ID/time, source label, preview/live origins, selected viewport, path-by-path screenshots, page title, visible text, visible links and buttons, document width/overflow, and concise detected differences. `source: "demo"` is never represented as a real run. Reports are stored in browser local storage only after import.

## Safety and limitations

- Local runner binds to loopback; never expose its port to the public internet.
- URL validation allows HTTP(S), public hostnames and local development origins; blocks credentials embedded in URLs, non-HTTP schemes, private network targets and localhost unless explicitly allowed for development.
- The runner opens only supplied URLs/paths, verifies host resolution is public, sets a strict per-page timeout, uses read-only observation and does not interact with page controls. It revalidates routes stay on the original origin.
- A difference is a review signal, not proof of a defect. Dynamic content, consent banners, fonts and timing may cause screenshot changes.
- Screenshots can contain visible personal data. Keep reports private and remove them when finished.
- This is not a security scanner, accessibility certification, load test or substitute for manual QA.

## Development

`npm test` runs the safety and report tests. `npm run check` checks JavaScript syntax. Full browser tests require `npm install` and `npx playwright install chromium`.

## License

MIT. See `LICENSE`.

Run both viewports by default or add `--viewport desktop` or `--viewport mobile`. Run only on sites you trust and control; the local browser is not a network security sandbox. An off-origin redirect is not captured, but a browser may initiate a redirect request before it is detected.
