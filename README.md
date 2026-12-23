# Bullettlang

**A modular, template-driven programming language that compiles `.bullang` source into web, 3D and backend projects.**
Write blocks in English, 中文, Español or हिन्दी (even mixed in one file), then build a working site, serve it with a
zero-dependency native backend, or generate PHP / Node / Python / Kotlin logic from the same program.

```
bullettlang build app.bullang --out dist      # compile
bullettlang serve --dir dist --port 8080      # run it: no PHP, no MySQL, no npm packages
bullettlang translate app.bullang --to zh     # English <-> 中文 <-> Español <-> हिन्दी
```

> **Invented by Payton Bullett, AI engineer.** See [Authorship & Project Attribution](#authorship--project-attribution) at the end.

---

## Highlights

- **Block syntax** with strict, readable rules: kebab-case names, `[ ]` bookends, `'strings'`, `;` connector, `./ comments /.`
- **32 built-in blocks**: UI (`text`, `button`, `box`, `form`, `overlay`, `video`, `feed-scroller`, `3d`, ...), logic (`var`, `if`, `repeat`, `function`, `class`, `call`), and backend (`database`, `api`, `login`, `twofa`, `webrtc`, `crypto`, `recommend`, ...)
- **Polyglot source**: English, Mandarin Chinese (native `【 】 ； ， ‘ ’` punctuation), Spanish and Hindi, mixable block by block
- **Native backend** (`bullettlang serve`): sessions, TOTP and passkeys, uploads, WebRTC signalling, an encrypted embedded database (`.bldb`), all on Node built-ins
- **Header-based target isolation**: only the languages your header allows are emitted (`webstatic`, `webfull`, `web3d`, `android`, `webstyle`)
- **Generate-only policy**: a missing PHP / MySQL / Android SDK never breaks a build
- **Browser runner**: `engine/bullettlang-web.js` runs `<bullang>` tags live, with the same behaviour as a built app
- **Single-binary friendly**: templates and language maps are embedded, so a compiled CLI needs no `prefabs/` or `locales/` folder
- **Security by default**: escaped UI slots, prepared statements, workspace-jailed `file` operations, signed build manifest

## Quick start

Requirements: **Node.js 16+**. Optional: `ffmpeg` (HLS + thumbnails for video uploads), PHP/MySQL only if you want to run the generated PHP target.

```bash
git clone <this-repository>
cd bullettlang
chmod +x bin/bullettlang.js scripts/*.sh

node bin/bullettlang.js check demo/app.bullang                      # validate
node bin/bullettlang.js build demo/app.bullang --out dist           # compile
node bin/bullettlang.js serve --dir dist --port 8080                # http://127.0.0.1:8080
```

Install the command (`bullettlang`) system-wide, or use a package:

```bash
./scripts/install.sh                    # npm link / global npm install of the `bullettlang` command
sudo dpkg -i dist-pkg/bullettlang_1.0.0_linux.deb      # Debian / Ubuntu
dpkg -i dist-pkg/bullettlang_1.0.0_termux.deb          # Termux (Android)
bullettlang --version                   # Bullettlang v1.0.0
```

## The language in one minute

```
bullettlang webfull + web3d

./ A comment. /.

var score; 10

box [
    class; hero,
    layout; 'column',
    text [
        print; 'Score: {{score}}',
        class; title
    ],
    button [
        print; 'Add',
        class; btn,
        onclick; [ call, 'add-point' ]
    ]
]

function [
    name; 'add-point',
    inputs; '',
    output; score,
    var [
        score; score + 1
    ]
]

style-title [
    color; '#60a5fa',
    title; true,
    bold; true,
    align-center; parent
]
```

| Rule | Form |
|------|------|
| Names | lowercase kebab-case (any script: `score`, `分数`, `स्कोर`) |
| Bookends | `[` `]` |
| Strings | `'...'` |
| Comments | `./ ... /.` |
| Connector / separator | `; ` (semicolon + space) / `,` |
| Indent | 4 spaces per level |
| Variables | `var score; 10` or `var [ score; 10 ]` |
| Live text | `{{score}}` in any string updates when `score` changes |

### Headers

| Header | Languages | Nestable |
|--------|-----------|----------|
| `webstatic` | HTML, CSS, JavaScript | yes |
| `webfull` | HTML, CSS, JavaScript, PHP, MySQL | yes |
| `web3d` | HTML, CSS, JavaScript, ThreeJS, WebXR | yes |
| `android` | Kotlin, JetpackXR, Godot | no |
| `webstyle` | CSS | yes |

Combine with `+`: `bullettlang webfull + web3d`.

### The 32 blocks

| Group | Blocks |
|-------|--------|
| Layout and content | `box`, `text`, `button`, `link`, `image`, `textfield`, `form`, `overlay`, `video`, `feed-scroller`, `media-picker`, `3d` |
| Styling | `style-CLASSNAME` (colours, sizing, gradients, and relative alignment: `align-center`, `-leftof`, `-rightof`, `-above`, `-below`, `-centerabove`, ...) |
| Logic | `var`, `if`, `repeat`, `function`, `class`, `call`, `operators` |
| Data and network | `get`, `api`, `database`, `database-configure`, `recommend`, `file`, `crypto` |
| Accounts and realtime | `login`, `twofa`, `webrtc`, `video-chunck` |
| App shell | `pwa` |

`3d` blocks support pointer, touch, keyboard and Meta Quest controller raycasting through `onclick; [ call, 'fn' ]` and `cursor`. A network block (`get`, `crypto`, `twofa`, `media-picker`, ...) placed inside a `function` is compiled and awaited, so later statements see its result. Responses like `{"ok":true,"rows":[{"click_number":5}]}` are unwrapped into plain values.

## Write it in your language

Keywords can be written in **English, 中文, Español or हिन्दी**, and alternated freely inside one file. The compiler normalizes everything to canonical English before parsing, so there is no separate "translated" dialect to maintain.

```
bullettlang webfull

text [
    print; 'Score: {{score}}',
    class; title
]

变量 分数； 0

函数 【
    名称； ‘加分’，
    输入； ‘’，
    输出； 分数，
    变量 【
        分数； 分数 + 1
    】
】

按钮 【
    打印； ‘加一分’，
    类； btn，
    点击时； 【 调用， ‘加分’ 】
】

base-de-datos [
    nombre; 'juego',
    tipo; 'bullettdb',
    tabla; 'puntuaciones'
]

शैली-title [
    रंग; 'सफेद',
    बोल्ड; सही,
    संरेखण-केंद्र; पेरेंट
]
```

- Names you choose (variables, functions, CSS classes, ids) are never translated and can use any script: `分数`, `स्कोर`, `.标题`, `#提示层`.
- Native punctuation is accepted outside strings and comments: `【 】 ［ ］ ； ， ‘ ’ “ ” 。/ /。` (and Hindi `।/ /।`).
- Booleans: `真 假`, `verdadero falso`, `सही गलत`. Operator words (`和 或 非`, `y o no`, `और या नहीं`) work inside `check` / `open-when` conditions.
- **Translate a whole file:**

```bash
bullettlang translate app.bullang --to zh --out app.zidan     # en | zh | es | hi
```

Every translation is verified to compile to the identical program before it is written, and round trips between all four languages are lossless. The browser runner accepts `<bullang>` and, for Chinese, `<zidan>` tags. Add a language by dropping its translated schema into `locales/source/` (see `scripts/build-locales.js`).

## Native backend: `bullettlang serve`

`bullettlang build` writes a `bullett-server.json` describing the app's backend. `bullettlang serve` runs it with Node built-ins and the bundled `lib/bullettdb.js` only.

| Route | Behaviour |
|-------|-----------|
| `POST /api/signup`, `/api/login`, `/api/logout`, `GET /api/me` | Argon2id (when your Node has it) or scrypt password hashes, HMAC-signed `HttpOnly` session cookie, rate-limited login |
| `api` blocks | `require-auth`, parameterised SQL subset over the embedded database, then a sandboxed `run [ ... ]` evaluator (no `eval`) |
| `POST /api/twofa/*` | RFC 6238 TOTP (replay-protected), one-time backup codes, WebAuthn passkeys |
| `POST /api/upload`, `/api/video-chunk` | Multipart uploads with an extension allow-list; chunked video with HLS and thumbnails when `ffmpeg` is installed |
| `POST <webrtc-url>` | In-memory signalling rooms (join, offer, answer, ice, leave) for 1:1 or group calls |
| `GET /api/recommend` | Live ranking from the database (`rank(table, score-by, limit)`) |
| `POST /api/file` | Jailed to `data/workspace/`; only the operations your program declares |

Secrets live in `data/secret.key` (mode 0600), or set `BULLETT_SECRET`. The server refuses to start if the database cannot be decrypted, so data is never overwritten. Behind HTTPS, forward `X-Forwarded-Proto: https`; for passkeys behind a proxy set `BULLETT_ORIGIN` and `BULLETT_RP_ID`.

## Browser runner

```html
<script src="engine/bullettlang-web.js"></script>
<bullang>
  text [ print; 'Hello {{name}}', class; greeting ]
</bullang>
```

`engine/bullettlang-web.js` is **generated** from the same sources as the CLI (`node scripts/sync-engine.js`), so built apps and live tags behave identically.

## Generated output

`build` produces `index.html`, `assets/style.css`, `assets/runtime.js`, a WebAssembly math module with a JS fallback, `manifest.json` + `sw.js` (for `pwa`), `bullett-server.json`, and, when logic blocks exist, `logic/javascript.js`, `logic/node.js`, `logic/php.php`, `logic/python.py` and `logic/kotlin.kt`. `webfull` adds PHP/MySQL files; `android` adds Gradle/Kotlin and Godot projects. A `build-manifest.json` records SHA-256 hashes and an HMAC signature.

## Standalone binary and packages

```bash
node scripts/embed-prefabs.js      # embeds templates (.tpl) and language maps (locales/)
./scripts/build-binary.sh          # needs Bun: https://bun.sh
./scripts/build-deb.sh             # dist-pkg/bullettlang_1.0.0_{linux,termux}.deb
./scripts/make_zip.sh              # ../bullettlang-release.zip
```

## Project layout

```
bin/bullettlang.js        CLI: check | build | serve | translate
lib/                      parser, code generator, i18n-syntax, native server, BullettDB
prefabs/<block>/*.tpl     editable templates; prefabs/_client/ is the browser runtime
locales/                  zh / es / hi alias maps (built from the translated schemas)
engine/                   browser runner (generated from engine/*.src.js)
demo/                     example programs, including polyglot-omni and polyglot-zh
scripts/                  packaging, embedding, schema audit, tests
bullettlang_schema.json   the language definition (32 blocks)
```

## Tests

```bash
npm test               # scripts/test-integration.js
node scripts/audit-schema.js   # every schema block and slot is implemented
```

The suite covers CLI check and build, WebAssembly, the TOTP standard vectors, every native server route over real HTTP, the polyglot normalizer and round trips, and (when Python Playwright and Chromium are present) real-browser checks including WebRTC and passkeys. At the time of writing it runs 369 checks.

## Contributing

Issues and pull requests are welcome, especially around the native server, the language maps, and new blocks. Edit templates in `prefabs/`, then run `node scripts/embed-prefabs.js` and `node scripts/sync-engine.js` before committing. Please keep `npm test` green.

## License

[MIT](LICENSE). See the notice below regarding AI-generated code.

---

## Authorship & Project Attribution

* **Project Lead & System Architect:** Payton Bullett
* **Development Method:** Directed AI Code Generation (Vibe Coding)

### Notice on AI Co-Creation & Copyright Waiver

This project was conceptualized, architected, engineered, and directed by **Payton Bullett**. The underlying source code implementation was primarily synthesized using generative AI tools under human prompt control, structural guidance, and iterative debugging.

Pursuant to United States Copyright Office guidance regarding machine-generated works:

* Raw AI-generated code blocks carry no independent human copyright claim and belong to the public domain.
* Payton Bullett claims full creative credit as the Project Director, System Architect, and Repository Maintainer for the overall design, selection, arrangement, and orchestration of the Bullettlang language, compiler, and toolchain.
* Community contributions and refinements to strengthen the parser, code generators, native server, performance, and security are explicitly encouraged.
