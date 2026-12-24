# Website review and screenshot notes

## Design decisions

- Lead with the purpose of the app, a direct Mac App Store link, and a real product screenshot.
- Follow the design of the app: a calm surface, one accent color, few elements, exact edges. `mdu.yml` uses the window and text colors of the app (`#ffffff` and `#1d1d1f`, `#262626` and `#edeef0`). The accent is slightly darker or lighter than in the app, so that links stay readable.
- No animated banner and no decorative icons. Show a complete window only where the page is about that window. Everywhere else, show the detail that the text is about.
- Explain the same workflow in German and English: choose a lesson or timed practice, practise with keyboard hints, review results.
- Replace decorative illustrations and developer-facing Xcode captures with current product views. Privacy and distribution claims are explained in text.
- Keep the existing page URLs and the local MDU workflow. Use built-in navigation and theme handling rather than introducing another site framework. Move legal links into a consistent footer so they do not create a documentation sidebar on desktop.
- Make support actionable and describe the independent developer in a short, personal About page.
- Remove unqualified security guarantees and speculative platform plans. Preserve contact information and the substance of the privacy notices.

## Page review

| Pages | Changes |
| --- | --- |
| `de/README.md`, `en/README.md` | Clear value proposition, visible download link, product preview, concise benefits, macOS requirement, language link. |
| `de/features/`, `en/features/` | Short summary with one detail image per topic, keyboard navigation, appearance, and local storage. |
| `de/support/`, `en/support/` | Direct email contact, useful bug-report details, public GitHub feedback, privacy reminder. |
| `de/team/`, `en/story/` | Short first-person account; no speculative release promises. Existing URLs retained. |
| `de/kontakt/`, `en/contact/` | Contact details retained; aligned primary navigation order. |
| German privacy pages and English privacy section | Removed absolute security guarantee, corrected app naming and outdated self-links, retained processing descriptions. |

## Structure

Both languages have the same structure, so a change on one side has an obvious counterpart on the other.

| German | English | Content |
| --- | --- | --- |
| `grundlagen/` | `basics/` | Touch typing itself: home row, finger zones, Shift key, posture, practice plan. Useful without the app. |
| `anleitung/` | `guide/` | How to use the app, one topic per page, with detail images. |
| `features/` | `features/` | Short summary that links into the guide. Do not repeat instructions here. |

The finger zones follow the app: German uses the ISO layout, English the US ANSI layout. Terms and button names follow the app in the respective language. The English site is written in American English, because Ten Typing Fingers is sold in the US store.

Texts are plain and personal, without dashes and advertising phrases. `includes/abbreviations.md` holds the short explanations for WPM, ISO, and ANSI.

## Screenshot provenance

App version 1.19.0, captured on 24 December 2026.

The captures come from a separate demo copy of the app with its own identifier, settings, and invented sample data. Personal training data is not used. Training values illustrate the interface and are not performance promises.

Final assets: four Light/Dark scene pairs per language. These sixteen PNGs show the complete native macOS window at 1200 × 900 points (2400 × 1800 pixels), with window controls, transparent corners, and no drop shadow. The Light/Dark detail pairs are cropped from the same kind of capture, without scaling, recoloring, or reconstruction.

- Cut menus, dialogs, and cards exactly at their own edge, with the same rectangle in both appearances. Never cut through a menu or a keyboard.
- Windows, menus, and dialogs get `.image-frame`. Keyboards, hands, the typing line, and cards have no frame. They sit directly on the page, because the page has the same background as the app. If the window color of the app changes, change `mdu.yml` and the captures together.
- Crop the typing line where it fades out by itself, so that no word is cut off.
- Check the PNG header after cropping. `sips` replaces the `sRGB` chunk with `gAMA` and `cHRM`, and browsers then show the background too dark. The files need the `sRGB` chunk.
- Tables and lists next to a screenshot use the same order as the screenshot.
- Set `width` to half the pixel width, so that details appear at the size they have in the app.

Both homepages have one gallery. It starts with active practice, followed by results, lessons, and timed practice. Keep images of different heights out of one gallery, because MDU reserves the height of the tallest one.

Capture each scene in both appearances with the same state and framing, at 100% app zoom. The English site uses US lessons and the US keyboard layout, because Ten Typing Fingers is sold in the US store.

| Scene | Acceptance criteria |
| --- | --- |
| Lesson selection | Legible lesson titles and keyboard coverage, complete visible cards, no open menu. |
| Timed practice | Topics, speed, and history visible, no open menu. |
| Active practice | Exercise text, highlighted key, and finger-zone guidance visible together. |
| Results | Populated speed and accuracy, keyboard analysis and timeline visible, no transient celebration overlay. |

## Verification

Run `dotnet tool restore`, then `dotnet mdu lint` and `dotnet mdu render` for both `de` and `en`. The local tool manifest and CI Docker digest both pin MDU 6.12.1.

The container builds anchors for umlauts differently from macOS (`ueben` instead of `uben`). Give a heading with an umlaut a fixed anchor such as `{#ueben}` if another page links to it. Run `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1 dotnet mdu lint de` to check locally what the container will report.

In a browser, check explicit Light and Dark plus automatic appearance, the matching image in the lightbox, primary navigation, download links, and narrow layouts. A pair must display exactly one image in every appearance.

## Check with every app release

- Default settings, limits, and menu names in the guide.
- Lesson names in the practice plan (`grundlagen/ueben`, `basics/how-to-practice`).
- Number of languages and input sources (home, features, keyboard page) and the list of MacBook models.
- Keyboard shortcuts, compared with the app.
- Store links. Ten Typing Fingers is only available in the US, all other countries have Ten Fingers. A store link without a country code does not work.

## Completed checks

Checked on 24 December 2026 with MDU 6.12.1:

- Both MDU roots pass `lint`, `render`, and `check-site`.
- All pages were reviewed from five points of view: UI design, UX design, documentation, product ownership, and marketing. Statements about the app were compared with version 1.19.0.
- Every page was loaded at 375 pixels to look for horizontal overflow. Selected pages were viewed at 1280 pixels and in both appearances.
- Below about 1220 pixels, MDU shows the page navigation as a sidebar instead of tabs.

Production deployment is handled by `.github/workflows/website-build.yml` after a push to `main`. The workflow renders both languages and atomically activates the release.
