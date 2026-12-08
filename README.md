# SDA static website

Edit the HTML, CSS, and screenshot in `src/`. The complete, dependency-free website is generated in `dist/`. It includes a real copy of the offline Windows installer, its SHA-256 checksum, SDA branding, and an actual application screenshot. The hero queue is labeled as an illustration. No external fonts, analytics, APIs, or JavaScript framework are required. Native download links and FAQ disclosures work without JavaScript.

## Build a release

Website headings use Archivo Black from Google Fonts, served locally from `src/assets/fonts/archivo-black.ttf`. Its SIL Open Font License is included alongside the font in `OFL-Archivo-Black.txt`. Body text keeps the system font stack.

From the repository root:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Website\Build-Website.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File .\Tests\Run-InstallerTests.ps1
```

The website builder first refreshes the canonical `dist/SDA-Setup.exe`, checks its version against the Chrome extension, then copies it to the website. It generates `release.json`, `release.js`, and the downloadable checksum directly from that file and packages the complete website as `../dist/SDA-Website.zip`. Run it for every release. `-SkipSetupBuild` is only for preparing a website after a successful setup build.

## Preview

```powershell
python -m http.server 8080 --directory Website/dist --bind 127.0.0.1
```

Open http://127.0.0.1:8080. To publish using your static host, upload the **contents** of `Website/dist/`, including `downloads/`, preserving relative paths. The installer is approximately 75 MiB: choose a host that accepts files of that size and permits Windows executable downloads. Serve `.exe` as `application/octet-stream`, preferably with `Content-Disposition: attachment`. Avoid long-lived caching on `release.json`, `release.js`, and the stable installer URL; invalidate them on updates.

The installer is currently unsigned. The download section and FAQ disclose that fact. Chrome approval is required for its unpacked extension and a reload is required after updates.


## Documentation hub

The website's Documentation section links to `docs/index.html`, three HTML guides, and three downloadable PDF papers. `Tools/Build-Documentation.ps1` synchronizes these from the shared source, and the website builder verifies documentation before packaging. Upload the complete `docs/` folder with the rest of the website; no external service is needed to read the guides.
