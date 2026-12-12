# AI Experimentation

A hub for my AI-assisted development projects. Each project lives in its own
repository and is cloned alongside this one for local reference; this README
indexes them with summaries and links.

The project folders are separate git repositories checked out side by side
(not submodules), so they are not committed into this repo — the links below
point to each project's GitHub home.

## Projects

### File Commander — [BenW1997/File-Browser](https://github.com/BenW1997/File-Browser)

Local path: `file_browser/`

A fully AI-generated Android dual-pane file manager, built foldable-first for
the Galaxy Z Fold 8: single-pane on the cover screen, expanding to dual panes
with a navigation rail and inspector when unfolded. Kotlin 2.0.21 with Jetpack
Compose and Material 3, MVVM + `StateFlow`, Coil for thumbnails, and an
OLED-black-first theme with optional Material You.

Covers copy/move/rename with batch support, a trash bin, zip/extract, file
hashing, regex search, a storage analyzer, and image/text viewers. Storage is
abstracted behind a `StorageProvider` interface: direct file API with
all-files access, or Storage Access Framework for a limited mode. Design and
UI-review notes live in the project's `docs/` folder.

### Ben Wong Portfolio — [BenW1997/BenW1997.github.io](https://github.com/BenW1997/BenW1997.github.io)

Local path: `BenW1997.github.io/` · Live at [benw1997.github.io](https://benw1997.github.io)

My personal portfolio and résumé site: a single hand-written HTML/CSS page
(no framework) hosted on GitHub Pages. About section, an experience timeline
(Fastenal, Honeywell Intelligrated, ThorDrive, Ocado), and a projects grid —
embedded software, C/C++, Python, Linux, Docker, Azure, Bluetooth/LoRa/RFID.