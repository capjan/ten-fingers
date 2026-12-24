# Website review and screenshot notes

## Design decisions

- Lead with the purpose of the app, a direct Mac App Store link, and a real product screenshot.
- Explain the same workflow in German and English: choose a lesson or timed practice, practise with keyboard hints, review results.
- Replace decorative illustrations and developer-facing Xcode captures with current product views. Privacy and distribution claims are explained in text.
- Keep the existing page URLs and the local MDU workflow. Use built-in navigation and theme handling rather than introducing another site framework. Move legal links into a consistent footer so they do not create a documentation sidebar on desktop.
- Make support actionable and describe the independent developer in a short, personal About page.
- Remove unqualified security guarantees and speculative platform plans. Preserve contact information and the substance of the privacy notices.

## Page review

| Pages | Changes |
| --- | --- |
| `de/README.md`, `en/README.md` | Clear value proposition, visible download link, product preview, concise benefits, macOS requirement, language link. |
| `de/features/`, `en/features/` | Matching training walkthroughs, four product scenes, optional hints, keyboard navigation, appearance, and local storage. |
| `de/support/`, `en/support/` | Direct email contact, useful bug-report details, public GitHub feedback, privacy reminder. |
| `de/team/`, `en/story/` | Short first-person account; no speculative release promises. Existing URLs retained. |
| `de/kontakt/`, `en/contact/` | Contact details retained; aligned primary navigation order. |
| German privacy pages and English privacy section | Removed absolute security guarantee, corrected app naming and outdated self-links, retained processing descriptions. |

## Screenshot provenance

App version 1.19.0, captured on 24 December 2026.

The captures come from a separate demo copy of the app with its own identifier, settings, and invented sample data. Personal training data is not used. Training values illustrate the interface and are not performance promises.

Final assets: four Light/Dark scene pairs per language. Both homepages present the four scenes in a theme-aware gallery. All sixteen PNGs show the complete native macOS window at 1200 × 900 points (2400 × 1800 pixels), with window controls, transparent corners, and no drop shadow. No cropping, recolouring, or reconstruction of the app content is applied.

Capture each scene in both appearances with the same state and framing, at 100% app zoom. The English site uses US lessons and the US keyboard layout, because Ten Typing Fingers is sold in the US store.

| Scene | Acceptance criteria |
| --- | --- |
| Lesson selection | Legible lesson titles and keyboard coverage, complete visible cards, no open menu. |
| Timed practice | Topics, speed, and history visible, no open menu. |
| Active practice | Exercise text, highlighted key, and finger-zone guidance visible together. |
| Results | Populated speed and accuracy, keyboard analysis and timeline visible, no transient celebration overlay. |

## Verification

Run `dotnet tool restore`, then `dotnet mdu lint` and `dotnet mdu render` for both `de` and `en`. The local tool manifest and CI Docker digest both pin MDU 6.12.1.

In a browser, check explicit Light and Dark plus automatic appearance, the matching image in the lightbox, primary navigation, download links, and narrow layouts. A pair must display exactly one image in every appearance.

## Completed checks

Checked on 24 December 2026 with MDU 6.12.1:

- Both MDU roots pass `lint`, `render`, and `check-site`.
- Eight image pairs contain distinct Light and Dark PNGs with 2400 × 1800 pixels. Language, keyboard layout, and state match within each pair.
- Browser checks cover the home and features pages, with explicit Light and Dark appearance across the two languages, at 1280 pixels and at 375 pixels without horizontal overflow.
- Below about 1220 pixels, MDU shows the page navigation as a sidebar instead of tabs. This is unchanged from the previous version.

Production deployment is handled by `.github/workflows/website-build.yml` after a push to `main`. The workflow renders both languages and atomically activates the release.
