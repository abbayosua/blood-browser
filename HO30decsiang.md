# Context Handoff — Blood Browser Fork (30 Desember 2026)

Dokumen ini merangkum seluruh konteks percakapan, perubahan yang sudah dikerjakan, hasil verifikasi, dan pekerjaan yang belum selesai. Dibuat atas permintaan user untuk summary.

## 1. Lokasi dan environment

- Repo: `/Users/user/Documents/blood-browser` (git repo, branch `main`, belum ada commit baru)
- Mesin: macOS 26.6.1 (Build 25G76), Apple Silicon arm64, 16 GB RAM, 8 CPU
- Layar fisik: 2 display aktif (ID 1 dan 2), resolusi logis utama 1440x900, screenshot Retina 2880x1800
- Blood toolchain:
  - `~/.zshrc` ditambah: `export PATH="$HOME/.blood/bin:$PATH"`
  - Installed toolchain: `v0.0.21`, `v0.0.23`, `v0.0.24`, `v0.0.25`, `v0.0.26`
  - Default sekarang: `v0.0.21` (di-install via `./install.sh toolchain` untuk mencocokkan pin repo `workspace.blood:24` dan `package.lock`)
  - `blood --version` → `blood 0.0.21 (#6a1e4800, store vintage #84dcf744)`
- Release binary lama (dari GitHub) juga terpasang di `~/.local/bin/blood-browser` versi `0.1.12`
- Binary hasil build fork: `/Users/user/Documents/blood-browser/out/blood-browser` versi `0.1.1` (26 MB)

## 2. Permintaan user dan status

| Permintaan | Status |
|---|---|
| Pelajari codebase, cek SDK Blood, kenapa ringan vs Chrome | Selesai (analisis) |
| Masukkan Blood SDK ke PATH untuk development | Selesai (`~/.zshrc`) |
| Cek bisa tembus Cloudflare Turnstile dengan metode Scrapling | Selesai dianalisis: tidak bisa; solver mekanis sudah di-embed tetapi Turnstile asli tetap memblokir |
| Buat UA seperti Apple macOS, fingerprint seperti Safari | Selesai sebagian (permukaan utama; engine tetap Blood) |
| Embed solver Turnstile | Selesai sebagai fitur (`--solve-turnstile`, API field, tool `solve_turnstile`), tetapi tidak efektif untuk Cloudflare asli |
| Kenapa tidak ganti engine jadi Safari | Dijelaskan: Safari = WebKit/JavaScriptCore; Blood engine sendiri |
| Buat Blood Browser punya mode headed | Selesai — window native macOS via Blood `pkg/ui` |
| Hitung RAM headed vs Chrome headed | Selesai — angka di bawah |
| Tambahkan URL address bar untuk navigate | Selesai — address bar, tombol Go, Enter; diuji live |
| Cek Peekaboo untuk kontrol Mac | Installed & diuji |
| Cek/install SpaceO untuk virtual display | Installed & diuji sebagian; blocked sementara oleh memory pressure sistem |
| List fitur browser yang belum ada | Selesai (bagian akhir percakapan) |
| Tulis `HO30decsiang.md` berisi seluruh context | File ini |

## 3. Perubahan kode di repo

Semua perubahan belum di-commit (`git status --short`):
- Modified (daftar utama):
  - `pkg/net/identity.blood`
  - `pkg/engine/web/win_global.blood`
  - `pkg/engine/web/win_navigator.blood`
  - `pkg/engine/web/gen_window.blood`
  - `pkg/engine/web/inspect.blood`
  - `pkg/engine/web/win_tests.blood`
  - `pkg/engine/web/worker_tests.blood`
  - `pkg/engine/web/portable_tests.blood`
  - `pkg/webgl/state.blood`
  - `pkg/app/package.blood`
  - `package.lock` (root)
  - `pkg/app/main.blood`
  - `pkg/app/cli.blood`
  - `pkg/app/api.blood`
  - `pkg/app/job.blood`
  - `pkg/app/render.blood`
  - `pkg/app/serve_docs.blood`
  - `pkg/app/bidi_hints.blood`
  - `pkg/app/cdp_cli.blood`
  - `pkg/app/cdp_front.blood`
  - `pkg/app/cdp_net.blood`
  - `pkg/app/cdp_page.blood`
  - `pkg/app/webdriver.blood`
  - `pkg/app/tools.blood`
  - `pkg/app/tools_page.blood`
  - `pkg/engine/web/...` (lihat atas)
  - `package.lock`
  - `tests/mcp/python_http.py`
  - `tests/webdriver/collectors.py`
  - `docs/ARCHITECTURE.md`, `docs/CDP.md`
  - `apps/web/content/docs/flags.mdx`, `apps/web/content/docs/mcp-tools.mdx`
- File baru (untracked):
  - `pkg/app/headed.blood`
  - `pkg/app/turnstile.blood`
  - `pkg/app/turnstile_tests.blood`

### 3.1 UA & fingerprint Safari

- `pkg/net/identity.blood`
  - `DEFAULT_PLATFORM = "MacIntel"` (semua target)
  - `DEFAULT_USER_AGENT = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/18.6 Safari/605.1.15"`
  - Tidak ada token `blood-browser`, tidak ada `Chrome/`
- `pkg/engine/web/win_global.blood`
  - `NavigatorID_vendor()` → `"Apple Computer, Inc."`
- `pkg/engine/web/win_navigator.blood`
  - `navigator.userAgentData` mengembalikan `undefined` kecuali `rt.host.tools.client_hints.is_object()` (hanya saat client memberi hint eksplisit)
  - fallback brand `Safari`, platform `macOS`, high entropy architecture `arm`, uaFullVersion `18.6`
- `pkg/engine/web/gen_window.blood`
  - Getter `Navigator.userAgentData` dan `WorkerNavigator.userAgentData` tidak meng-cache nilai `undefined`, supaya override client hints dinamis tetap terlihat
- `pkg/app/bidi_hints.blood`
  - `hint_headers()` tidak lagi mengirim default `Sec-CH-UA`, `Sec-CH-UA-Mobile`, `Sec-CH-UA-Platform`
  - Hanya mengirim header jika hints eksplisit dari emulation client
- `pkg/app/cdp_net.blood`
  - `Network/Emulation.setUserAgentOverride` membaca `userAgentMetadata` ke `p.host.tools.client_hints`
- `pkg/webgl/state.blood`
  - `UNMASKED_VENDOR_WEBGL` / `WEBGL_debug_renderer_info` → `Apple Inc.` / `Apple GPU`
  - `VERSION` → `WebGL 1.0` / `WebGL 2.0`
- `pkg/engine/web/inspect.blood`
  - `Tools.automated` default dari `true` → `false`
- `pkg/app/cdp_front.blood`, `pkg/app/cdp_cli.blood`, `pkg/app/cdp_page.blood`, `pkg/app/webdriver.blood`
  - Tambah `CdpPageConfig.webdriver: bool = false`
  - `page.host.tools.automated = config.webdriver` setelah `Tools.connect`, sehingga:
    - CDP biasa: `navigator.webdriver = false`
    - WebDriver session: `navigator.webdriver = true`
- Verifikasi fingerprint nyata dari binary build:
  ```json
  {"ua":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/18.6 Safari/605.1.15",
   "vendor":"Apple Computer, Inc.","platform":"MacIntel",
   "uad":"undefined","wd":false,"chrome":"undefined","plugins":0,"pdf":false,
   "tz":"UTC","gl":"Apple Inc.","glr":"Apple GPU","glv":"WebGL 1.0"}
  ```

### 3.2 Solver Turnstile

File baru `pkg/app/turnstile.blood`:
- Konstanta `TURNSTILE_STATE` (JS) mendeteksi:
  - `cType` di inline script: `non-interactive`, `managed`, `interactive`
  - `script[src]` berisi `challenges.cloudflare.com/turnstile/v`
  - Marker teks interstitial Cloudflare: `Just a moment`, `Performing security verification`, `Verify you are human`, `Checking if the site connection is secure`, `Attention Required! | Cloudflare`
  - Token `input[name="cf-turnstile-response"]`
  - Bounding box iframe `challenges.cloudflare.com` atau selector widget (`#cf_turnstile div`, `#cf-turnstile div`, `.turnstile>div>div`, `.main-content p+div>div>div`, `#challenge-stage`, `#cf-challenge-running`, `#challenge-form`)
- `turnstile_present(state)`: challenge ada jika `ctype != ""` atau `marker` atau (`embedded` && belum ada `token`)
- `click_page_at()`: klik dengan real mouse events melalui `hit_at` (traverse frame/iframe) lalu `web.user_move` / `user_down` / `user_up`
- `solve_turnstile(mut p, timeout_ms)`:
  - Polling discovery maksimal 5 detik
  - Maksimal 3 attempt klik di `(x + 27, y + 26)`
  - Setelah klik tunggu hingga 10 detik agar challenge hilang
  - Retry jika masih ada
- Integrasi:
  - `pkg/app/job.blood`: field `pub solve_turnstile: bool = false`
  - `pkg/app/render.blood`: dijalankan setelah initial wait dan sebelum `wait_selector` / `wait_function` / `advance_ms` / `actions`
  - `pkg/app/cli.blood`: flag `--solve-turnstile`
  - `pkg/app/api.blood`: field JSON/query `solve_turnstile`; `FIELDS` 61 → 62
  - `pkg/app/serve_docs.blood`: schema Boolean untuk `solve_turnstile`
  - `pkg/app/tools.blood`: tool `solve_turnstile`
  - `pkg/app/tools_page.blood`: implementasi tool `solve_turnstile` dengan state multi-tick (`tool_turnstile`, `tool_turnstile_state`)
  - `pkg/app/turnstile_tests.blood`: 4 test

Hasil uji solver:
- Fixture lokal (HTML simulasi widget Turnstile):
  - `blood-browser markdown --solve-turnstile --html '...'` → `Challenge cleared`
  - `blood-browser run script.js` dengan `await page.solve_turnstile()` → `Cloudflare Turnstile cleared.`
- Cloudflare asli:
  - `https://www.scrapingcourse.com/cloudflare-challenge` → masih `Performing security verification` + Ray ID (11,27 detik), tidak tembus
  - `https://nopecha.com/demo/cloudflare` → masih challenge Cloudflare; stderr `blood-browser: page did not settle`
- Kesimpulan: solver-nya mekanis benar (deteksi + klik), tetapi server Cloudflare tidak menerbitkan token/clearance karena fingerprint engine Blood berbeda dari Safari/Chrome.

### 3.3 Headed mode + address bar

File baru `pkg/app/headed.blood`:
- Dependency baru di `pkg/app/package.blood`:
  ```blood
  Dep { name: "ui", source: .Blood, allow_ffi: true, allow_callbacks: ["blood_ui_live_relayout_cb"] }
  ```
- `package.lock` diperbarui via `blood pkg lock` (18 verified dependencies, ui + deps).
- `pkg/app/main.blood`:
  - `provide { std.sys.Host, std.os.Libc, std.sys.ProcSys, std.tasks.PoolTasks, ui.WindowHost, Sys }`
  - Sebelum `command(args, entered)`: `if args.len() > 0 && args[0] == "open" { return open_command(args)? }`
- `pkg/app/cli.blood`:
  - INTRO menambah `open URL  Render a page and show it in a native headed window`
- Implementasi `headed.blood`:
  - `HeadedMsg { None, Edit { change: ui.FieldChange }, Go }`
  - `HeadedState { image: ui.ImageId, page_w: f32, page_h: f32, field: ui.TextField, navigate: bool = false }`
  - `headed_draw()`:
    - Root column padding 4, gap 4
    - `v.key(ui.KeyIn.Enter, ui.Mods {}, HeadedMsg.Go)`
    - Row berisi `v.text_field("address", "", s.field, FieldSpec { w: .Fill, h: .Fixed(28.0) }, ...)` dan `v.button("go", "Go", HeadedMsg.Go)`
    - `v.image("page", ui.Size { w: s.page_w, h: s.page_h }, s.image)`
  - `headed_on()`: `Edit` → `s.field.apply_change(change)`; `Go` → `s.navigate = true; cmds.quit()`
  - `open_command(args)`:
    - Parse pakai `parse_batch(.Screenshot, args)` (mendukung semua option page, termasuk `--viewport`, `--user-agent`, `--timeout`, `--solve-turnstile`)
    - Validasi harus 1 URL
    - `render(job)` → `Output` (PNG) → `image.decode()` → RGBA8
    - `ui.Window.open(win_w, win_h, "Blood Browser", ui.tokens.Theme.Dark, ui.SurfaceMode.Standard {})`
      - `win_w = page_w + 8`, `win_h = page_h + 40`
    - `sh.upload_image(pixels, w, h)`
    - Loop:
      - `let scene = ui.Scene.new<HeadedMsg>(win_w, win_h)`
      - `sh.run_with(mut scene, mut state, 16u64, headed_draw, headed_on)`
      - Jika `state.navigate == false` → keluar
      - `tidy_url(state.field.value)` → URL baru; jika error → print stderr, kembalikan field ke URL lama
      - `render(next_job)` → decode → `sh.replace_image(...)`
      - Update `state.image`, `state.page_w`, `state.page_h`, `state.field.value`, `current`
      - `sh.set_title("Blood Browser - $current")`
    - Return 0 saat window ditutup; 2 jika window gagal dibuka; 6 jika decode gagal; meneruskan kode error page jika render gagal
- `pkg/app/headed.blood` dapat menimbulkan modifikasi palsu di `git status`: file untracked sampai di-commit.

Verifikasi headed:
- Build:
  - `blood check app.main` → `ok: check`
  - `blood build app.main -o out/blood-browser` → `ok: built app.main -> out/blood-browser`
- Live test window:
  - `./out/blood-browser open --viewport 1000x600 https://example.com`
  - Window native macOS muncul (screenshot diverifikasi).
  - Window title awal: `Blood Browser`
  - Address bar tampil berisi `https://example.com`, tombol `Go` tampil.
- Uji navigasi lewat tombol Go dan Enter (memakai synthetic Quartz CGEvent di sesi ini):
  - Klik Go dengan field berisi `https://example.org` → window title berubah menjadi `Blood Browser - https://example.org`.
  - Klik address field, `Cmd+A`, paste `https://example.org`, tekan Enter → window title berubah dari `Blood Browser` menjadi `Blood Browser - https://example.org`; address bar menampilkan URL baru; gambar halaman diganti.
- Catatan: saat pengujian pertama kali, window sempat berada di posisi off-screen `Y=-946`; SpaceO `adopt` kemudian memindahkannya ke virtual display 3 di `x=1480, y=40`.

## 4. Test suite yang sudah dijalankan

Semua dari repo `/Users/user/Documents/blood-browser`:

- `blood check app.main` → `ok: check`
- `blood test pkg/engine/web/portable_tests.blood` → `3 passed`
- `blood test pkg/app/turnstile_tests.blood` → `4 passed`
- `blood test pkg/app/api_tests.blood pkg/app/tools_tests.blood pkg/app/turnstile_tests.blood` → `25 passed`
- `blood test pkg/app/cli_tests.blood pkg/app/tools_tests.blood pkg/app/api_tests.blood pkg/app/turnstile_tests.blood pkg/engine/web/portable_tests.blood pkg/engine/web/win_tests.blood pkg/engine/web/worker_tests.blood` → `97 passed, 0 failed` (85 executed, 12 cached)
- `node tests/smoke/smoke.mjs out/blood-browser` → `41 passed, 0 failed` (final rerun setelah build terakhir)
  - Catatan: pernah gagal sementara 37/41 pada depth test waktu system load sangat tinggi (load average ~21) karena timeout 60 detik; direct depth test dan rerun penuh berikutnya 41/41 lulus.

## 5. Analisis Scrapling / Patchright / Cloudflare (ringkas)

Lokasi clone sementara:
- `/tmp/scrapling` (Scrapling 0.5.4 main; installed Python package: `scrapling 0.5.1`)
- `/tmp/patchright` (Patchright driver patches)
- Python system: Python 3.14.6, `patchright 1.63.0`, `playwright 1.63.0`, Chrome terpasang `159.0.8154.113` (`/Applications/Google Chrome.app`)

Metode Scrapling:
- `StealthyFetcher` memakai Patchright (Playwright yang dipatch) di atas Chromium/Chrome asli.
- Patchright:
  - Menghindari `Runtime.enable` (menjalankan JS di isolated ExecutionContext via UtilityScript)
  - Menonaktifkan Console API
  - Flag Chromium: tambah `--disable-blink-features=AutomationControlled`, hapus `--enable-automation`, `--disable-popup-blocking`, `--disable-component-update`, `--disable-default-apps`, `--disable-extensions`
  - Init script via route injection; evaluasi default `isolatedContext: true`
- Scrapling solver (`scrapling/engines/_browsers/_stealth.py`):
  - Deteksi `cType` managed/interactive/non-interactive atau embedded Turnstile
  - Klik mouse di sekitar checkbox `(x + 26..28, y + 25..27)`
  - Retry maksimal 3 kali

Hasil uji Scrapling di mesin ini:
- Scrapling + bundled Patchright Chromium `headless=True, solve_cloudflare=True`:
  - `https://www.scrapingcourse.com/cloudflare-challenge` → HTTP 200, "You bypassed the Cloudflare challenge! :D"
  - `https://nopecha.com/demo/cloudflare` → HTTP 200, `NopeCHA - CAPTCHA Demo`, log `The turnstile version discovered is "interactive"` lalu `Cloudflare captcha is solved`
- Plain Playwright + Chrome headless → kedua situs 403 `Just a moment...`
- Plain Playwright + Chrome headful → scrapingcourse lolos konten, nopecha tetap 403
- Scrapling + real Chrome headless → gagal; Scrapling + real Chrome headful → lolos keduanya

Kesimpulan: Patchright headless bisa tembus karena browser di bawahnya Chromium asli dan leak otomasi CDP dipatch, bukan karena trik UA/flag semata. Blood bukan Chromium/WebKit, sehingga tidak bisa disamakan hanya dari permukaan.

## 6. Pengukuran RAM/CPU headed vs Chrome headed

Metodologi:
- macOS 26.6.1, halaman `https://example.com`, viewport 1280x720 (Chrome dan Blood)
- `ps -o rss`, `footprint -p`, `top -l ... -pid`
- Chrome headed dijalankan dengan profil baru `/tmp/bb_chrome_profile`:
  ```sh
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
    --user-data-dir=/tmp/bb_chrome_profile --no-first-run \
    --no-default-browser-check --disable-session-crashed-bubble \
    --window-size=1280,720 https://example.com
  ```

Hasil (versi headed awal, example.com):
| Browser | Proses | Total RSS | Total phys_footprint |
|---|---:|---:|---:|
| Blood Browser headed | 1 | ~89 MB (88.976–89.376 KB) | 122 MB (peak 129 MB) |
| Chrome headed (profil baru) | 7 | ~681 MB | ~211 MB |

Rasio:
- `phys_footprint`: 122 MB vs 211 MB → sekitar **1,7× lebih kecil** untuk Blood
- Total RSS: 89 MB vs 681 MB → sekitar **7,6× lebih kecil** (RSS Chrome menjumlah shared memory framework berkali-kali, jadi footprint lebih adil)
- Selama startup/warming, Chrome sempat 845–1.022 MB RSS; stabil di 681–738 MB
- Catatan: sample headed Blood yang dibiarkan terbuka lama bisa berubah karena GC/render: tercatat RSS turun ke ~35 MB saat idle di SpaceO dengan `phys_footprint` sekitar 77–146 MB; peak `phys_footprint` sempat 832 MB saat halaman Reddit berat dirender (user/window sempat menavigasi ke `http://reddit.com`).
- Pengukuran versi dengan address bar pada example.com:puncak awal ~205 MB RSS lalu settle ~134–142 MB dalam 30 detik; setelah navigasi ke example.org settle ~93,5 MB RSS, phys_footprint 146 MB (peak 151 MB).
- Saat window menampilkan Reddit (dari pengukuran user-facing): RSS 96.960–96.976 KB (~94,7 MiB), phys_footprint 77 MB, peak footprint 832 MB, CPU steady ~1,7–2,1%, total CPU 26,98 detik dalam elapsed 3:29.

## 7. Peekaboo

- Instalasi:
  - Release resmi `openclaw/Peekaboo` v4.11.1 (`peekaboo-macos-arm64.tar.gz`)
  - Checksum verified: `9f85be8ec2129f6c9bb7d1f2cd54f3023c4b7489731ea0051bd3976263ff7fe4`
  - Lokasi: `~/.local/peekaboo/` (binary `peekaboo`, `libswiftCompatibilitySpan.dylib`, LICENSE, README, VERSION)
  - Symlink: `~/.local/bin/peekaboo`
  - `codesign --verify --deep --strict` → exit 0
  - `peekaboo --version` → `Peekaboo 4.11.1`
- Permission (`peekaboo permissions status`):
  - Source: Peekaboo Bridge
  - Screen Recording (Required): Granted
  - Accessibility (Required): Granted
  - Event Synthesizing (Optional): Granted
- Uji pada window Blood Browser (window ID 64726, PID 84405):
  - `peekaboo see --app blood-browser --no-remote --json --path /tmp/pb_capture2.png` → berhasil capture 1008x640, ~0,8 detik, tanpa mengubah window aktif. Frontmost tetap `Terminal`.
  - AX tree Blood terbaca: `elem_3` AXTextField `https://example.com` (`is_value_settable: false`), `elem_4` AXButton `Go`, tombol close/minimize/fullscreen, group.
  - `peekaboo click --app blood-browser --on elem_4 --snapshot ...` → `deliveryMode: background`, title window berubah dari `Blood Browser` menjadi `Blood Browser - https://example.com`. Frontmost tetap `Terminal`.
  - `peekaboo press escape --window-id 64726 --snapshot ...` → `delivery_mode: background`, `delivery_mechanism: window_targeted_events`, `dispatch_state: dispatched`, `mutation_dispatched: true`.
  - `peekaboo type "https://example.org" --app blood-browser --snapshot ... --clear` → **ditolak** karena field Blood custom (`is_value_settable:false`, focused element tetap `AXWindow`):
    - `error.code: INTERACTION_FAILED`
    - `error.message: The Accessibility text receiver no longer matches the exact target; observe it again.`
    - `effect: refused`, `mutation_dispatched: false`
  - `peekaboo type ... --snapshot ... --at 500,18` → ditolak `VALIDATION_ERROR: --at is outside the captured exact window` saat window berada off-screen (`Y=-946`).
  - Kombinasi `--at` + `--app` → `VALIDATION_ERROR: --at derives its exact target from --snapshot; remove app/window selectors`.
- Ketersediaan permission:
  - `peekaboo permissions request accessibility --json` → `granted:true, already_granted:true, prompt_triggered:false`
  - `peekaboo permissions request screen-recording --json` → `granted:true`
  - `peekaboo permissions request event-synthesizing --json` → `granted:true, already_granted:true, prompt_triggered:false`

## 8. SpaceO

- Instalasi:
  - Release resmi `ParthJadhav/SpaceO` v1.1.2
  - Command: `bash /tmp/spaceo/install.sh --yes --no-clients --no-setup </dev/null`
  - Installed:
    - `/Users/user/.local/bin/spaceo`
    - `/Users/user/Applications/SpaceO Viewer.app`
  - Verifikasi installer: publisher signature, checksum, notarization, Gatekeeper → OK
  - Source clone: `/tmp/spaceo`
- `spaceo doctor` / `spaceo doctor --json`:
  - macOS 26.6.1
  - `runtime APIs`: virtual-display ok, focus-without-raise n/a (intentionally disabled; input falls back ke per-PID delivery), space-query ok, per-pid-events ok, ax-window-id ok
  - `canDrive: true`, `canCapture: true`, `display lifecycle: ready`
  - `accessibility`: ok, `screen-recording`: ok
  - caller attributed to: `Terminal (/System/Applications/Utilities/Terminal.app)`
- `spaceo setup --no-self-test --json` → `ok: true`, semua prerequisites pass (runtime apis, accessibility, screen recording, daemon, daemon input, daemon capture); self-test skipped karena flag.
- Daemon:
  - `spaceo daemon` dijalankan di background; PID `91494` (masih hidup, RSS ~24 MB, CPU 0%).
- Session:
  - Lease: `01B6CB8C-0D59-4F20-876D-2F8C047B6B2A`
  - `spaceo session create --session bloodtest --json` → berhasil setelah menunggu memory pressure turun:
    - `ok: true`
    - exclusive display `displayID=3`, 1920x1080, logicalBounds `[[1440,0],[1920,1080]]`
    - `sessionsPerDisplay: 1`
  - Percobaan awal gagal dengan:
    - `errorCode: display_creation_failed`
    - `error: could not create the agent display: host health refused: memory_pressure. display changes paused. Wait for two quiet intervals and retry`
- Adopt Blood:
  - `spaceo adopt --pid 84405 --session bloodtest --lease 01B6CB8C-0D59-4F20-876D-2F8C047B6B2A --json`
  - `ok: true`, outcome `confirmed`, route `accessibility-placement`
  - Window Blood `windowID=64726`, 1008x640 dipindah dari `X=236, Y=-946` ke `X=1480, Y=40` di display virtual 3
  - Isolation checks: menu_bar_owner passed, window_server_front_process passed (inferred), key_input_route passed (inferred), text_input_route passed (inferred), cursor_location passed, active_space passed → verdict `intact`
  - Frontmost app tetap `Terminal`; display fisik user (1,2) tidak berubah.
- Screenshot via SpaceO:
  - `spaceo screenshot --session bloodtest --lease ... -o /tmp/spaceo_blood.png`
  - Output: `captured window 64726 (1008x640, rendered=true)`
  - Gambar diverifikasi menampilkan address bar `https://example.com`, tombol Go, dan konten halaman.
- AX tree via SpaceO:
  - `spaceo ax --session bloodtest --lease ... --json`
  - 7 actionable elements:
    - `[0] Group`
    - `[1] Group`
    - `[2] TextField — https://example.com`
    - `[3] Button — Go`
    - `[4] Button`
    - `[5] Button — zoom window`
    - `[6] Button`
- Click via SpaceO:
  - `spaceo click --session bloodtest --lease ... --element 2 --json`
  - `outcome: confirmed`, `route: accessibility-action`, `windowID: 64726`
- Type via SpaceO:
  - `spaceo type 'https://example.org' --session bloodtest --lease ... --replace --submit --json`
  - Gagal aman:
    - `errorCode: unsupported_target`
    - `error: target rejected the operation: replace requires a text selection attributable to the requested window; nothing typed`
    - Tidak ada input terkirim, tidak ada fokus diambil.
- Coordinate click/type berikutnya belum selesai diuji karena host health SpaceO berubah menjadi blocked:
  - `memoryPressure: 2`, `reasons: ["memory_pressure"]`
  - `displaySafety.state: blocked`
  - `display safety circuit is open: host health: memory_pressure; stop live work and inspect docs/DISPLAY_SAFETY.md before recovery`
  - Penyebab: tekanan memori/swap sistem dari proses lain, bukan dari kode Blood.
- Kondisi SpaceO sekarang:
  - Daemon PID `91494` masih hidup.
  - Session `bloodtest` dan virtual display 3 masih aktif; Blood window (PID 84405) masih di display virtual 3 pada `x=1480, y=40`.
  - `spaceo session destroy --session bloodtest --lease ... --keep-apps --json` → masih ditolak oleh safety circuit memory_pressure.
  - `spaceo daemon stop --lease ... --json` → juga ditolak oleh safety circuit yang sama.
  - Setelah tekanan memori normal, cleanup:
    ```sh
    spaceo session destroy --session bloodtest --lease 01B6CB8C-0D59-4F20-876D-2F8C047B6B2A --json
    spaceo daemon stop --json
    ```
  - Catatan: jika ingin self-test SpaceO penuh, jalankan `spaceo setup` saat memory pressure normal (tanpa `--no-self-test`).

- System Settings yang dibuka: `open "x-apple.systempreferences:com.apple.preference.security?Privacy_ScreenCapture"` → panel *Screen & System Audio Recording* tampil, toggle `SpaceO Viewer` dan `Terminal` dalam kondisi ON. Permission yang sama sudah Granted, jadi macOS tidak menampilkan dialog prompt baru (`prompt_triggered: false`).

## 9. Fitur browser yang belum ada (rekap dari jawaban terakhir)

Sumber: `docs/SUPPORT.md:20-34`, `docs/CDP.md:192-193`, `docs/WEBDRIVER.md:270-297`, `tools/idl/MISSING.md`, `apps/web/content/docs/about/limitations.mdx`, dan pembatasan headed mode kita.

### Headed UI (fork kita)
Belum ada: tab/multi-tab, back/forward/reload/stop, history, klik/hover/ketik/keyboard ke DOM, scroll halaman (headed hanya bitmap statis), live repaint, resize reflow, find-in-page, zoom, print UI, download UI, bookmarks, extensions, DevTools UI, context menu, text selection, drag/drop, dialog native/file picker UI, multi-window/popup UI, autocomplete/favicon/loading state.

Diimplementasikan sekarang: `blood-browser open [OPTIONS] URL` dengan address bar, tombol Go, Enter, navigasi penuh dengan render ulang.

### Media & grafis
- Audio dan video tidak di-fetch/decode; `play()` rejected; player/poster tetap ditampilkan (`docs/SUPPORT.md:27,34`)
- WebRTC, WebTransport, WebMCP (`docs/CDP.md:193`)
- WebGL GPU asli — software rasterizer dengan batas waktu/instruksi (draw >1,2s atau 350ms setelah 2,4s context; `OUT_OF_MEMORY`, `docs/SUPPORT.md:30`)
- Rendering identik Chrome (`docs/SUPPORT.md:23`)
- Tagged PDF lengkap — baru basic text structure, bukan reading order penuh, gambar belum dideskripsikan (`docs/SUPPORT.md:22`)
- Sebagian WebIDL member belum ada: `CSS.highlights`, beberapa `FontFace` variation, `Element.getBoxQuads/convert*`, `Document.ariaNotify`, `PerformanceLargestContentfulPaint`, `LayoutShift`, `PerformanceLongTaskTiming`, `window.fetchLater`, method `SVGSVGElement`, dll (`tools/idl/MISSING.md`)

### JavaScript & performa
- Belum ada JIT/machine-code compiler; JS interpreter, halaman web app berat bisa lebih lambat (`apps/web/content/docs/about/limitations.mdx`)
- Belum lengkap semua DOM/CSS/JS standar

### CDP / DevTools
- Tidak ada target untuk cross-site frames (tetap di target induk)
- Tidak ada prerendering, DevTools windows, installed web apps, WebMCP, WebRTC, WebTransport
- Ditolak dengan error: vision deficiencies, automatic dark mode, sensors, idle state, page scales selain 1, pausing di debugger
- Trace lebih sedikit event daripada Chrome; JS coverage per function, bukan per block

### WebDriver / BiDi
- Belum lolos semua test standar yang lolos di Chrome:
  - Selenium: 708/743 (95,29%)
  - Selenium BiDi: 856/896 (95,54%)
  - WPT BiDi: 5476/5932 (92,31%)
  - WPT classic: 3494/3648 (95,78%)
  - Puppeteer native BiDi: 1170/1412 (82,86%)
- BiDi belum lengkap: child trees, workers, realm targeting, sandbox isolation, channels, preload scope, subscription replay/filters, console payloads/ordering, prompt policies, client windows, emulation, CDP bridging
- DOM depth BiDi dibatasi 48; service workers tidak diekspos sebagai realm BiDi
- Input belum lengkap: beberapa mouse simultan independen, gesture scrolling kontinu, pen properties penuh, OS clipboard, interpolasi pointer kontinu, beberapa special key/drag-drop/double-click

### Stealth/anti-bot
- Halaman yang memblokir browser otomatis akan memblokir Blood (`docs/SUPPORT.md:28`)
- Turnstile Cloudflare asli belum tertembus; solver baru mekanis
- Fingerprint engine tetap Blood, bukan WebKit/Safari atau Chromium

### Platform / keamanan
- Build native Windows x64 masih eksperimental; full CLI lewat WSL/Docker
- Belum diaudit keamanan; TLS Blood belum diaudit (`docs/SUPPORT.md:29`)
- Hosted model provider/paid search sebagian baru diuji dengan respons lokal

## 10. Proses yang masih hidup

Dicek terakhir:
- `84405` — `./out/blood-browser open --viewport 1000x600 https://example.com` (window sudah di-adopt SpaceO ke display virtual 3, posisi x=1480,y=40; RSS sekitar 35–95 MB tergantung siklus halaman)
- `91494` — `spaceo daemon` (RSS ~24 MB, CPU 0%)
- Blood `serve --cdp` lama (PID 4215, 68168, 69025) masih terlihat dalam state `T` (stopped) setelah dicoba di-kill; tidak memakai CPU/RAM berarti (~592 KB RSS masing-masing).

Tidak ada perubahan permission sistem yang dilakukan; hanya panel System Settings yang dibuka untuk dilihat user.

## 11. Perintah penting

Build dan test dari repo:
```sh
cd /Users/user/Documents/blood-browser
export PATH="$HOME/.blood/bin:$PATH"
blood check app.main
blood build app.main -o out/blood-browser
blood test pkg/app/turnstile_tests.blood
blood test pkg/app/cli_tests.blood pkg/app/tools_tests.blood pkg/app/api_tests.blood pkg/app/turnstile_tests.blood pkg/engine/web/portable_tests.blood pkg/engine/web/win_tests.blood pkg/engine/web/worker_tests.blood
node tests/smoke/smoke.mjs out/blood-browser
```

Menjalankan headed browser:
```sh
./out/blood-browser open --viewport 1000x600 https://example.com
./out/blood-browser open --viewport 1000x600 --solve-turnstile https://example.com
```

Melihat fingerprint:
```sh
./out/blood-browser eval --script 'JSON.stringify({ua:navigator.userAgent,vendor:navigator.vendor,platform:navigator.platform,uad:typeof navigator.userAgentData,wd:navigator.webdriver,gl:document.createElement("canvas").getContext("webgl").getParameter(0x9245),glr:document.createElement("canvas").getContext("webgl").getParameter(0x9246)})' https://example.com
```

Cek permission:
```sh
peekaboo permissions status
peekaboo permissions request screen-recording --json
peekaboo permissions request accessibility --json
peekaboo permissions request event-synthesizing --json
spaceo setup --no-self-test --json
spaceo doctor --json
```

Membersihkan session SpaceO setelah memory pressure normal:
```sh
spaceo session destroy --session bloodtest --lease 01B6CB8C-0D59-4F20-876D-2F8C047B6B2A --json
spaceo daemon stop --json
```
