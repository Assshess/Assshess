# Alessandro Perez

**Software developer · KDE contributor**

I build offline-first mobile apps and desktop tools, and I upstream the fixes I need.
I care about the unglamorous parts: sync, permissions, packaging and tests.

Engineering student at UCAB Guayana, Venezuela.

---

### Selected work

**[KDE Kirigami](https://invent.kde.org/frameworks/kirigami/-/merge_requests/2227)** — monochrome `ImageColors` · `C++` `QML`
Plasma's "accent color from wallpaper" silently fell back to Breeze blue on black-and-white wallpapers because `ImageColors` returned an empty palette. I fixed the sampling path for monochrome images; the change was reviewed by Marco Martin and merged by Nate Graham in [MR !2227](https://invent.kde.org/frameworks/kirigami/-/merge_requests/2227). Closes [bug 468299](https://bugs.kde.org/show_bug.cgi?id=468299).

**[OPN Login](https://github.com/Assshess/opn-login)** — Android · `Kotlin`
Signs in to the UCAB Guayana captive portal automatically when the phone joins campus Wi-Fi. Foreground service, credentials encrypted with the Android Keystore, one retry per connection, and a pause-on-rejection rule to avoid lockouts. CI runs detekt, lint and unit tests.

**IBRAH** — clinical scoring app · `Flutter` `Supabase` `SQLCipher`
Offline-first patient records and seven clinical calculations for SaliLab, a dental practice. Encrypted local database, Supabase auth and sync, patient sharing with read/write permissions, PDF reports, and a Spanish/English interface. Private client work.

**macOS-style dock for Plasma 6** — `QML` `C++`
Built configurable Super+1–9 shortcuts for an existing plasmoid: launch pinned apps, activate running windows and cycle grouped windows. [Feature branch](https://github.com/Assshess/plasma-macos-dock/tree/feat/configurable-global-shortcuts-safe).

**Draradomile** — studio site template · `React 19` `TypeScript` `Three.js`
Persistent WebGL fluid shader, GSAP and Lenis scroll, scroll-driven 3D type, and editorial case pages.

---

### Toolbox

| | |
|---|---|
| **Mobile** | Flutter, Dart, Kotlin, Android SDK, SQLite/SQLCipher |
| **Desktop** | Qt/QML, C++, CMake, KDE Frameworks, Plasma |
| **Web** | TypeScript, React, Next.js, Tailwind, Three.js |
| **Backend** | Supabase, PostgreSQL, SQL, REST |
| **Ops** | Linux (Arch), Docker, GitHub Actions, Git |

---

### Currently

- Building **IBRAH 1.4** for SaliLab (Flutter, Supabase).
- Preparing **OPN Login** for its Play Store release.
- Contributing to **KDE Kirigami**.

Open to internships and freelance work in mobile, desktop or developer tooling.

---

<sub>Venezuela · [Email](mailto:ssanperezdev26@gmail.com) · [KDE GitLab](https://invent.kde.org/assshess) · [University work](https://github.com/Asshess)</sub>
