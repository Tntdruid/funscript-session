# Noter til Claude

## TvFin-integration (lavet 2026-11-16, fra TvFin-chatten)

Funscript Session kan nu afspilles på et Samsung-tv via **TvFin** (`D:\OneDrive\Code Stuff\TvFin`,
https://github.com/Tntdruid/TvFin), brugerens egen Jellyfin-app til Tizen.

**Hvad der er lavet her i Funscript:**
- `remote.py` (LAN-serveren på port 8001, samme som mobil-fjernbetjeningen):
  - `stream_file()` – fælles Range-streaming (bruges nu også af `server.py` `send_video`).
  - Parring à la Quick Connect: `POST /tv/pair?name=…` → `{id, code}` (4 cifre, udløber efter 5 min, maks 5 åbne),
    `GET /tv/pair/<id>` → `pending | approved {key, handy} | denied | expired` (svaret udleveres kun én gang).
  - `GET /tv/hello` (uden nøgle) → `{app: "Funscript Session", name: <pc-navn>}`, så TvFin kan finde PC'en ved at
    scanne nettet på port 8001. Afslører intet andet.
  - Læs-kun endpoints med nøglen (`?k=` = `remote_key`): `/tv/info`, `/tv/sessions` (inkl. `thumbVideoId`),
    `/tv/sessions/<id>` (id, name, totalMs, clips, actions, vib, vib2 – vib-sporene bruges af tv'ets Intiface), `/tv/media/<videoId>` (Range), `/tv/thumb/<videoId>`.
  - CORS (`Access-Control-Allow-Origin: *`) og `OPTIONS` på `/tv/...`.
- `server.py`: `GET /api/tv/pending` og `POST /api/tv/answer {id, allow, handy}` (kun 127.0.0.1).
- `web/`: banner nederst til højre "📺 Et tv vil forbinde · kode …" med Tillad/Afvis og "Send Handy-opsætningen med"
  (sender `handyAppId`/`handyKey` fra browserens localStorage – de gemmes ikke på serveren). Adressen til tv'et vises
  under Fjernbetjening (`#tvAddress`). Polles hvert 3. sek mens fjernbetjeningen er slået til.
  Vigtigt: `#tvPair` skal stå FØR `<script>`-tags i `index.html` (ellers fejler `app.js` ved opstart).
- README: afsnittet "📺 Se sessioner på tv (TvFin)".

**I TvFin** (`app/js/funscript.js`): `Fun` (parring/endpoints, gemt pr. TvFin-bruger i localStorage
`tvfin-funscript`), `Handy` (port af `web/handy.js`, ES5-venlig) og `FunPlayer` (afspiller klip efter klip med
AVPlay; sessionstid = `clip.offsetMs + (videoTid - clip.startMs)`; Handy stoppes ved klipskift og startes igen ved
`started`; drift-korrektion hvert 5. sek hvis > 300 ms). Skærme `funpair` og `funscript` i `app/js/app.js`.

**Tilføjet 2026-11-16:** tv'et melder tilbage via `POST /tv/sessions/<id>/played`, `POST /tv/stats/tick {seconds}`
og `POST /tv/resume {sessionId, ms}` (tom krop = færdig/ryd); `GET /tv/resume`. Positionen er den samme
`resume`-indstilling som PC'en bruger, så man kan fortsætte på tv eller PC. I TvFin: `Fun.played/tick/saveResume/resume`,
`FunPlayer.start(cfg, id, exit, startMs)` og en "▶ Fortsæt «navn» fra …"-knap øverst på Funscript-skærmen.

**Tilføjet 2026-11-28, brugt i TvFin 1.12.0:** stemme-coachen. `GET /tv/voice?k=…` →
`{events: {event: ["/tv/voice/<key>.mp3", …]}}` (kun de linjer, der er optaget; vælg tilfældigt én pr. gang) og
`GET /tv/voice/<key>.mp3` (mp3, CORS). Listen over linjer pr. øjeblik ligger ét sted: `funlib.VOICE_LINES` (PC-appen
henter den også via `/api/voice` → `events`). Hvornår der siges hvad, står i `web/app.js` `coachTick()`: `start`,
`warmupEnd`, `faster`/`slower`/`pause`/`burst`/`edge`/`finale` ved klipskift (ud fra `clip.targetSpeed`/`clip.surprise`),
`lastMinute`, `countdown` ved ca. 13 sek før slut, `count10`…`count1` hvert sekund de sidste 10 sek, `cum` ved slut
(ellers `end`); ikke nedtælling ved ∞ uendelig. Uvist om Tizen kan spille `Audio` samtidig med AVPlay – skal prøves.
TvFin har en kopi af `coachTick()` i `FunPlayer` (`app/js/funscript.js`); ret begge steder, hvis reglerne ændres.
`/tv/sessions/<id>` sender også `params` (bl.a. `targetSpeed`, som coachen bruger). Mangler en session vib-spor (bygget
med vib-tilstand "auto" uden vibrator på PC'en), regner `/tv/sessions/<id>` dem ud med `vib_from_strokes()`.

**Ikke lavet endnu / idéer:** Intiface/vibratorer fra tv'et (kræver ws til Intiface på PC'en), tempo (playback_rate),
edge-spil og stemme-coach på tv'et.

**Test-tip:** kør en kopi med egen database og porte, så de rigtige data ikke røres:
`FUNSCRIPT_DB=<kopi>.db FUNSCRIPT_PORT=18000 FUNSCRIPT_REMOTE_PORT=18001 FUNSCRIPT_REMOTE_HOST=127.0.0.1 python server.py`
(sæt `export_path` i kopiens settings til en temp-mappe, ellers skriver den .funscript-filer i `sessions\`).

## Portabel udgave

`make-portable.ps1` gør app-mappen portabel: `python\` (embeddable Python 3.12.10 + pip + librosa), `bin\`
(ffmpeg/ffprobe fra gyan.dev) og `data\` (cachen, kopieret fra `%LOCALAPPDATA%\FunscriptSession`). I koden:
`funlib.PORTABLE` er sand når `python\python.exe` findes (eller `FUNSCRIPT_PORTABLE=1`); så er `REMUX_DIR`
`data\cache` (thumbs/voice ved siden af), og `funlib.find_tool()`/`beatgen._FFMPEG` foretrækker `bin\`.
`Start Funscript.bat` bruger `python\python.exe` hvis den findes. `python\`, `bin\`, `data\`, `dist\` er i
`.gitignore`. `-Zip` laver en zip uden personlige data (db, sessions, Genererede scripts, data) til en release.

## Udgivelse ("push" i dette repo)

Første version var **1.0.0** (2026-11-20). Ved "push":
1. Syntaks-tjek: `python -W error -m py_compile funlib.py server.py remote.py beatgen.py` og `node --check web/*.js`
   (der er ingen testsuite) – plus en hurtig start af en kopi (`/api/health` viser versionen).
2. Hæv `VERSION` i `funlib.py` (ny funktion = minor, rettelse = patch).
3. Nyt afsnit øverst i **både** `CHANGELOG.md` (engelsk) og `CHANGELOG.da.md` (dansk). Nye funktioner også i
   **både** `README.md` (engelsk) og `README.da.md` (dansk).
4. Commit `vX.Y.Z: kort beskrivelse`, tag `vX.Y.Z`, push (også tagget) og GitHub-release med changelog-afsnittet.
