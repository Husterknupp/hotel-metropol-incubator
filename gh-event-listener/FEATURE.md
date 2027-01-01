# gh-event-listener — Feature Tracking

> Zentrales Dokument für Feature-Beschreibung, Architektur, offene To-Dos und Debug-Prozess.  
> Konsolidiert: Issue #1, PR #2 (geschlossen), PR #3 (aktiv).

---

## Feature-Beschreibung

Das Script pollt die GitHub Notifications API und triggert den OpenClaw-Agenten bei relevanten Events — ähnlich dem GitHub Copilot Flow.

### Use Cases

| # | Trigger | `reason` | `subject.type` | Klassifikation | TRUSTED_ACTOR Check | Agent-Nachricht |
|---|---------|----------|----------------|----------------|---------------------|-----------------|
| 1 | @-Mention in Kommentar | `mention` | egal | `comment` | ✅ via `latest_comment_url` | `React to Husterknupp's GitHub comment (repo XYZ)` |
| 2 | Antwort auf Thread wo Agent schon kommentiert | `comment` | egal | `comment` | ✅ via `latest_comment_url` | `React to Husterknupp's GitHub comment (repo XYZ)` |
| 3 | Issue/PR wird dem Agenten assigned | `assign` | Issue oder PullRequest | `issue` | ✅ via `subject.url` | `Work on Issue/PullRequest #N (repo XYZ)` |
| 4 | Agent wird als PR-Reviewer assigned | `review_requested` | PullRequest | `pr` | ❌ (GitHub enforced — nur Repo-Member) | `Review PR #N (repo XYZ)` |
| 5 | Kommentar auf Issue, das Agent erstellt hat | `author` | `Issue` | `comment` | ✅ via `latest_comment_url` | `React to Husterknupp's GitHub comment (repo XYZ)` |
| 6 | Kommentar auf PR, den Agent erstellt hat | `author` | `PullRequest` | `pr_review_comment` | ✅ pro Kommentar (siehe Batch-Handling) | `React to N review comment(s) on your PR #N …` (Inline-Batch) bzw. Einzel-Message (reguläre PR-Konversation) |

Events von unbekannten Akteuren → Warning-Nachricht an konfigurierten Discord-Channel.

**Batch-Handling für Inline-Review-Kommentare (Issue #8):** Ein abgeschickter Review bündelt mehrere Inline-Kommentare unter *einer* Notification. Für den Inline-Fall (`author` + `PullRequest` + `latest_comment_url=null`) holt der Listener daher **alle** Inline-Review-Kommentare (`/pulls/{n}/comments`), filtert pro Kommentar und schickt **einen** Event, der alle offenen Kommentare auflistet. Filterregeln pro Kommentar:
- eigener Bot-Account (`SELF_ACTOR`) → überspringen
- Kommentar in einem **resolved** Review-Thread → überspringen (Resolven = „keine Antwort nötig", via GraphQL `reviewThreads.isResolved`)
- bereits mit unserem 👀 gelockt → überspringen (schon bearbeitet)
- vertrauenswürdiger Autor → für den Batch sammeln
- Fremder → **Warnung + Lock** (verhindert, dass derselbe Fremden-Kommentar bei jedem erneuten Auftauchen des Threads neu gewarnt wird)

Die Notification wird erst als gelesen markiert, wenn alle vertrauenswürdigen Kommentare gelockt und der Batch verschickt ist — so geht kein Kommentar mehr verloren. Reguläre PR-Konversationskommentare (mit `latest_comment_url`) behalten den Einzel-Pfad.

**Review mit Text (PR #18):** Eine Freigabe oder „Änderungen anfordern" mit Text („Lgtm. Merge, and deploy please") ist ein Review-Objekt, kein Kommentar: Sie steht weder in `/issues/{n}/comments` noch in `/pulls/{n}/comments`. Der Batch-Pfad berücksichtigt deshalb zusätzlich das **neueste** Review mit Text (`/pulls/{n}/reviews`) und schickt es im selben Event wie die Inline-Kommentare desselben Reviews. Ältere Reviews bleiben außen vor — sie wurden nie gelockt und würden sonst die Vergangenheit abspielen. Übersprungen wird das Review, wenn wir selbst danach gehandelt haben (eigener Inline- oder Konversationskommentar ist neuer → Selbst-Echo), wenn es schon 👀 trägt, oder bei eigenem Autor. Fremde Autoren → Warnung + Lock wie bei Inline-Kommentaren. Reviews ohne Text werden ignoriert.

**Bekannte Eigenheiten der Review-Behandlung (Einzel-Pfad, `mention`/`comment` ohne `latest_comment_url`):**
- Es gilt „der neueste einzelne Kandidat gewinnt". Hat ein Review Text *und* Inline-Kommentare, gewinnt meist das Review (`submitted_at` ist später), und nur das Review wird gelockt; die Inline-Kommentare bleiben ohne Lock. Der Agent erreicht sie über die Review-URL. Im Batch-Pfad (`author`) entfällt das, dort gehen beide zusammen raus.
- Bot-Reviewer (z.B. CodeRabbit) schreiben fast immer einen Review-Text. Der Einzel-Pfad löst deshalb öfter auf sie auf und warnt ohne Lock; taucht ein solcher Thread erneut auf und das Review ist noch das neueste, wiederholt sich die Warnung. Dasselbe Muster gab es schon bei Konversationskommentaren.

**Happy-Path-Kanalregel:** Jede Event-Message (nicht die Warnung) enthält die Anweisung, ausführlich auf GitHub zu antworten und in Discord gar nichts zu posten. Die Stille wird strukturell erzwungen — `sendEvent` wird für Happy-Path-Events mit `{ deliver: false }` aufgerufen, wodurch `--deliver` beim `openclaw agent`-Aufruf entfällt und der Turn auf der Hauptsession läuft, ohne dass die Antwort automatisch nach Discord zugestellt wird. Nur Warnungen (Fremden-Akteure) werden weiterhin mit `--deliver` verschickt und landen in Discord.

---

## Architektur

- **Polling**: Cron-basiert (~60s, via `run.sh`). Kein Daemon, kein HTTP-Inbound.
- **Trigger-Primitive**: `openclaw agent --session-key <key> --message "<text>"` — synchroner Agent-Turn über das Gateway, unabhängig vom Heartbeat/Active-Hours-Fenster. `--deliver` wird über `sendEvent(text, { deliver })` gesteuert: Default `true` (Warnungen), `false` für Happy-Path-Events (stille Zustellung, siehe Kanalregel oben). (`openclaw system event` wurde verworfen — puffert nur bis zum nächsten Heartbeat-Tick, siehe Issue #1.)
- **Isolierte Session für Warnungen (`sendWarning`)**: Warnungen laufen seit dem Fund vom 2026-07-19 nie mehr auf `agent:main:main`, sondern auf einem fixen, separaten Session-Key (`OPENCLAW_WARN_SESSION_KEY`, Default `agent:main:gh-warnings`) — gleicher Agent (`main`), gleiches Modell, gleiche Tools, aber eigenes leeres Transcript ohne laufenden Task-Kontext. Details siehe „Erledigt"-Eintrag unten und `README.md`.
- **Sticky `reason`-Erkennung**: `assign`/`review_requested` bleibt als `reason` bestehen, solange die Zuweisung/Review-Anfrage aktiv ist — auch für reine Folgekommentare auf demselben Thread. `isActuallyAComment()` unterscheidet über `subject.latest_comment_url` vs. `subject.url`: identisch → echte Zuweisung; unterschiedlich → tatsächlich ein Kommentar.
- **Selbst-Erkennung (`SELF_ACTOR`)**: Kommentare/Reaktionen des eigenen Bot-Accounts werden ignoriert — keine Warnung, kein Re-Trigger, aber Thread wird gelesen. Verhindert die Rückkopplungsschleife, in der jede eigene Antwort eine neue „untrusted actor"-Warnung erzeugt (Fund 2026-07-15).
- **Locking**: Emoji-Reaktion (`eyes`).
  - Echter Kommentar vorhanden → Reaktion auf dem Kommentar (`/issues/comments/{id}/reactions`)
  - Echte Zuweisung/Review-Anfrage (kein Kommentar vorhanden) → Reaktion auf dem Issue/PR selbst (`/issues/{n}/reactions`)
  - Inline-Review-Batch → Reaktion auf *jedem* offenen Inline-Kommentar (`/pulls/comments/{id}/reactions`)
  - Review mit Text → Reaktion per GraphQL (`addReaction` auf dem `PullRequestReview`-Knoten), da es für Reviews keinen REST-Reactions-Endpunkt gibt. Outcome-Reaktionen laufen denselben Weg.
  - Zweiter paralleler Lauf findet Reaktion → bricht ab. Bei echtem Fehler: Reaktion(en) entfernen → nächster Cron-Lauf verarbeitet erneut.
- **Outcome-Reaktionen (Issue #7, korrigiert in PR #16)**: 👀 bleibt das Pending-Signal — es gibt in der GitHub-Reactions-API keinen Sanduhr/Pending-Content (nur `+1`, `-1`, `laugh`, `confused`, `heart`, `hooray`, `rocket`, `eyes`), daher wird 👀 nie entfernt, sondern bei Erfolg um `rocket` (🚀, Default `SUCCESS_REACTION`), bei einem echten Fehler um `confused` (😕, Default `ERROR_REACTION`) und beim eigenen Timeout um `+1` (👍, Default `TIMEOUT_REACTION`) ergänzt — alle Reaktionstypen sind auf GitHub unabhängig, ein Kommentar kann mehrere gleichzeitig tragen.
  **Warum `TIMEOUT_REACTION` (Issue #6-Folgekommentar, PR #16-Review):** ohne sie sahen zwei ganz unterschiedliche Zustände identisch aus — ein bare 👀 bedeutete sowohl "unser eigener 11min-Timeout griff, Turn vermutlich noch gesund" als auch "der Prozess ist irgendwann still gestorben, bevor überhaupt ein Ausgang erreicht wurde" (z.B. Absturz zwischen Lock-Erwerb und `sendEvent`-Rückkehr). 👀+👍 markiert jetzt explizit den ersten Fall; ein bare 👀 ohne jede weitere Reaktion, das über einen Poll-Zyklus hinaus bestehen bleibt, zeigt jetzt spezifisch den zweiten, schwerer zu diagnostizierenden Fall an. Kein vollständiger Stale-Lock-Detektor (nichts prüft aktiv das Lock-Alter) — nur eine Möglichkeit, die beiden Zustände anhand der Reaktionen zu unterscheiden. `sendEvent`s eigener `execSync`-Timeout wurde von 5min auf 11min angehoben (über der CLI-eigenen 600s/10min-Turn-Grenze), und `err.code === "ETIMEDOUT"` unterscheidet "unser Timeout griff, Turn läuft vermutlich noch" (Lock bleibt unangetastet, kein Fehler, kein Retry) von einem echten CLI-Fehler. Live-Beleg für die Notwendigkeit des höheren Timeouts: PR #62 auf `party-insights-shenanigans`, 2026-07-23 — `execSync` warf `ETIMEDOUT` nach 5min, der Turn lief serverseitig weiter und schloss 36s später erfolgreich ab (Commit `9fa6e1e`), das alte Verhalten hätte das fälschlich als Fehler gemeldet und den Lock unnötig released.
  **Korrektur (Husterknupps Review auf PR #16, 2026-07-23):** Ein echter (nicht-Timeout-)Fehler released den Lock jetzt NICHT mehr. Die ursprüngliche Fassung tat das ("nächster Cron-Lauf retriedet"), aber echte Fehler (falsche CLI-Argumente, aufgebrauchtes Provider-Kontingent, kaputte Config) beheben sich nicht von selbst — ein Retry hätte exakt die 2026-07-20/21-Schleife wiederhergestellt, die dieses ganze Vorhaben eigentlich verhindern soll (siehe #7/#8). Ein echter Fehler hinterlässt jetzt 👀+😕 gemeinsam und bleibt sichtbar hängen, bis ein Mensch 👀 manuell entfernt (Behebung + neuer manueller Kommentar/Retrigger).
  **Zweite Korrektur (Husterknupps Review auf PR #16, 2026-07-23):** Die Notification wird jetzt in allen drei Fällen (Erfolg, echter Fehler, eigener Timeout) als gelesen markiert. Der Lock allein verhindert bereits jede weitere Verarbeitung — ein späterer Poll auf einer ungelesenen Notification hätte ohnehin nur "already locked" geloggt und nichts weiter getan. Ungelesen zu lassen hätte also kein zusätzliches Signal erhalten, nur wiederholte, unnötige API-Aufrufe verursacht. Das sichtbare Signal (👍/😕/🚀) liegt ohnehin auf dem Kommentar/Issue selbst, unabhängig vom Gelesen-Status der Notification.
  **Fehler-Taxonomie (was wir konkret erwarten):**
  - **Sofort (Sekundenbruchteile, `<10s`):** CLI-Argument-Fehler (z.B. das defekte `--message`, das die 2026-07-20/21-Schleife auslöste — 1291 Log-Zeilen, jede binnen Sekunden gescheitert) — scheitert beim Argument-Parsing, bevor überhaupt ein Modell-Call losgeht. Strukturell schnell, kein Zufall.
  - **≥11min (unser `execSync`-Timeout, `ETIMEDOUT`):** wird NICHT als Fehler behandelt, sondern als "vermutlich noch laufend" — 👀 bleibt, kein 😕, kein Release. Empirisch bislang: alle 38 bisher geloggten `ETIMEDOUT`-Fälle waren gesunde, nur zu langsame Turns (nie ein echter, langsam eintretender Fehler beobachtet).
  - **Dazwischen (Sekunden bis 11min):** kein einziger Fall dieser Art bisher in unseren Logs beobachtet — insbesondere kein Beleg dafür, dass ein aufgebrauchtes Provider-Kontingent langsam statt sofort scheitert. Das ist eine offene Lücke in unserer Evidenz (unser altes 5min-Timeout hat dieses Fenster nie sauber beobachten lassen), keine bestätigte Aussage, dass es diesen Fall nicht gibt. Träfe ein solcher Fall ein, würde er heute als "echter Fehler" behandelt (😕, kein Release) — das ist die sichere Default-Annahme für einen unbeobachteten Fall.
- **Actor-Auflösung**: GitHub Notifications API liefert kein `actor`-Feld. Wir folgen URLs:
  - `mention`/`comment` → `latest_comment_url` → `.user.login`
  - `author` + `latest_comment_url` gesetzt → `latest_comment_url` → `.user.login`
  - `author` + `PullRequest` + `latest_comment_url=null` → `/pulls/{n}/comments` (letzter Inline-Diff-Kommentar) → `.user.login`; zusätzlich das neueste Review mit Text (`/pulls/{n}/reviews`), siehe „Review mit Text"
  - `mention`/`comment` ohne `latest_comment_url` → neuester Eintrag aus Konversationskommentaren, Inline-Kommentaren und Reviews mit Text → `.user.login`
  - `assign`/`review_requested`, tatsächlich ein Kommentar (`isActuallyAComment`) → `latest_comment_url` → `.user.login`
  - `assign`/`review_requested`, echte Zuweisung → `subject.url` (Issue/PR-Ersteller) → `.user.login`
- **Adapter-Module**: `gh-adapter.js` (gh CLI), `openclaw-adapter.js`
- **Log-Kategorien**: `no_op` / `comment` / `issue` / `pr` / `pr_review_comment` / `error`

---

## Konfiguration

| Env-Variable | Default | Beschreibung |
|---|---|---|
| `TRUSTED_ACTOR` | `Husterknupp` | GitHub-Username, dessen Events verarbeitet werden |
| `SELF_ACTOR` | `arostovd` | Eigener Bot-Account. Events aus eigenen Kommentaren werden ignoriert (keine Warnung, kein Re-Trigger), damit sich der Listener nicht selbst füttert |
| `LOCK_REACTION` | `eyes` | Emoji-Reaktion als verteiltes Lock, verdoppelt als Pending-Signal (Issue #7 — s.o.) |
| `SUCCESS_REACTION` | `rocket` | Zusätzliche Emoji-Reaktion bei Erfolg (auf 👀 aufgesetzt, nicht ersetzt) |
| `ERROR_REACTION` | `confused` | Zusätzliche Emoji-Reaktion bei einem echten (nicht-Timeout-)Fehler |
| `TIMEOUT_REACTION` | `+1` | Zusätzliche Emoji-Reaktion, wenn `sendEvent` unseren eigenen 11min-`execSync`-Timeout trifft (`ETIMEDOUT`) — unterscheidet "wir wissen, dass unser Timeout griff" von einem seit Beginn aus unbekanntem Grund hängenden Lock (Issue #6, PR #16-Review) |
| `WARN_CHANNEL` | `null` | Discord-Channel für Third-Party-Warnungen |
| `OPENCLAW_WARN_SESSION_KEY` | `agent:main:gh-warnings` | Session-Key für Fremden-Warnungen — getrennt von `OPENCLAW_SESSION_KEY`, damit Warnungen nie den Task-Kontext einer laufenden Session erben (Fund 2026-07-19) |
| `OPENCLAW_WARN_REPLY_CHANNEL` | `discord` | Ziel-Channel für die isolierte Warn-Session, da diese (anders als `agent:main:main`) kein eigenes gebundenes Ziel hat (Fund 2026-07-22) |
| `OPENCLAW_WARN_REPLY_TO` | _(nicht gesetzt — erforderlich)_ | Ziel-Empfänger für die isolierte Warn-Session, z.B. `user:<discord-user-id>` (gleiches Format wie `openclaw agent --reply-to`). Bewusst ohne Default: identifiziert eine konkrete Person, jedes Deployment muss seinen eigenen Wert setzen statt einen fest im Repo hinterlegten zu erben. |
| `OPENCLAW_SESSION_KEY` | `agent:main:main` | Session-Key für vertrauenswürdige/Happy-Path-Events |
| `DEBUG` | `false` | `true`/`1` → debug logs + `markThreadRead` wird übersprungen |

**DEBUG-Modus**: `DEBUG=true node src/index.js`  
Im Debug-Modus werden Notifications *nicht* als gelesen markiert → Event bleibt beim nächsten Lauf sichtbar. Reaktionen (Lock) werden trotzdem gesetzt und müssen ggf. manuell entfernt werden.

---

## Offene To-Dos

Verbleibende Arbeit ist als eigene GitHub-Issues getrackt, nicht mehr inline hier:

- [#4](https://github.com/Husterknupp/hotel-metropol-incubator/issues/4) Live-Validierung `review_requested`-Flow + `reason=comment`-Thread-Antworten
- [#5](https://github.com/Husterknupp/hotel-metropol-incubator/issues/5) (Low priority) Flock-Guard gegen überlappende Cron-Läufe
- [#6](https://github.com/Husterknupp/hotel-metropol-incubator/issues/6) ✅ geschlossen (partiell erledigt, Husterknupp 2026-07-23): Sichtbares Fehler-Signal auf GitHub bei gescheitertem `openclaw agent`-Aufruf — durch die Outcome-Reaktionen aus #7/#16 abgedeckt (inkl. `TIMEOUT_REACTION`). Verbleibende Lücke (aktiver Stale-Lock-Detektor für einen still gestorbenen Prozess) bewusst nicht gebaut — als theoretisch eingestuft, da nie beobachtet; keine eigene Folge-Issue angelegt
- [#8](https://github.com/Husterknupp/hotel-metropol-incubator/issues/8) ✅ Batch-Verarbeitung aller Inline-Review-Kommentare — in diesem PR umgesetzt

### ✅ Erledigt

- [x] **PR #18 — Review-Text und hängender Lock** (Fund + Fix 2027-01-01): Eine Freigabe mit Text wurde als Selbst-Echo verworfen, weil das Review in keinem Kommentar-Endpunkt steht und unser älterer Kommentar als neuester galt. Reviews mit Text zählen jetzt als Kandidat (Einzel-Pfad) bzw. gehen im Batch mit (Reviewfund 1: `reason=author` hatte dieselbe Lücke). Außerdem: `acquireLock` unterscheidet `ALREADY_LOCKED` von „nichts zu locken"; ein bereits gelockter Thread wird als gelesen markiert statt minütlich neu geprüft (~1.480 Läufe an einem Tag). Tests 92/92 grün.
- [x] **PR #16 Review — Thread wird auch bei Fehler/Timeout als gelesen markiert** (Fund + Fix 2026-07-23, Husterknupps Review): Husterknupp fragte, warum die Notification bei einem sofortigen Fehler nicht als gelesen markiert wird, da ein erneuter Poll ohnehin nur "already locked" ergibt. Zu Recht — beide Codepfade (`run()`, `handlePrReviewCommentBatch()`) markieren den Thread jetzt auch bei echtem Fehler und bei `ETIMEDOUT` als gelesen, nicht nur bei Erfolg. Kein Signalverlust: das sichtbare Ergebnis (👍/😕/🚀) liegt auf dem Kommentar/Issue selbst, unabhängig vom Gelesen-Status. 4 Tests angepasst, 80/80 grün.
- [x] **Issue #6 — `TIMEOUT_REACTION` (👍) als Unterscheidungssignal** (Fund + Fix 2026-07-23, PR #16-Review): Husterknupp wies darauf hin, dass ein bare 👀 zwei unterschiedliche Zustände nicht unterscheidbar macht — "unser eigener Timeout griff" vs. "Prozess seit Minute 1 still gestorben". Neue Reaktion `TIMEOUT_REACTION` (Default `+1`) wird jetzt beim `ETIMEDOUT`-Fall zusätzlich zu 👀 gesetzt, in beiden Codepfaden (`run()`, `handlePrReviewCommentBatch()`). Kein aktiver Stale-Lock-Detektor (kein Lock-Alter-Check) — nur ein Unterscheidungssignal für den Fall, der bislang beobachtbar ist. 2 Tests angepasst, 80/80 grün.
- [x] **PR #16 Review — echter Fehler released den Lock nicht mehr** (Fund + Fix 2026-07-23, Husterknupps Review): Die erste #7-Fassung released den Lock bei jedem echten (nicht-Timeout-)Fehler, damit "der nächste Cron-Lauf retriedet" — Husterknupp merkte zurecht an, dass genau das die 2026-07-20/21-Schleife (1291 Log-Zeilen, dieselbe Argument-Fehler binnen Minuten wiederholt) wiederherstellt, da diese Fehlerklasse sich nicht von selbst behebt. Beide Codepfade (`run()` Einzelpfad, `handlePrReviewCommentBatch()`) released den Lock bei echtem Fehler jetzt nicht mehr — 👀+😕 bleiben zusammen sichtbar hängen, bis ein Mensch eingreift. Fehler-Taxonomie (was binnen Sekunden vs. was erst bei 11min als Timeout gilt vs. die unbeobachtete Lücke dazwischen) dokumentiert oben unter "Outcome-Reaktionen". 2 Tests umbenannt/angepasst, 80/80 grün.
- [x] **Issue #7 — Outcome-Reaktionen + realistischer Timeout** (Fund + Fix 2026-07-23): `execSync`-Timeout in `sendEvent` von 300000ms (5min, enger als die CLI-eigene 600s-Turn-Grenze) auf 660000ms (11min) angehoben; `err.code === "ETIMEDOUT"` unterscheidet "unser Timeout griff" (Lock bleibt, kein Fehler) von einem echten CLI-Fehler (löst — Stand PR #16-Review — KEIN Lock-Release mehr aus, siehe Eintrag oben). Bei Erfolg wird zusätzlich `rocket` auf denselben Lock-Zielen gesetzt (👀 bleibt bestehen, GitHub-Reaktionen unterschiedlichen `content`s sind unabhängig — vermeidet das von Husterknupp benannte Risiko einer fälschlich gelöschten Reaktion). Kein Sanduhr/Pending-Reaction möglich (GitHub-API kennt nur `+1`/`-1`/`laugh`/`confused`/`heart`/`hooray`/`rocket`/`eyes`) — 👀 allein bleibt daher das Pending-Signal. Ursprüngliche AC „Cron-Tick blockiert nicht während des Agenten-Turns" (Fire-and-Forget) wurde in der Issue-Diskussion bewusst zurückgestellt (Option a statt b) — synchron bleiben, aber mit realistischem Timeout und echtem Signal, bis Blockieren selbst zum beobachteten Problem wird. 5 neue Regressionstests, 80/80 grün.
- [x] **Konfiguration über `.env` statt Repo-Defaults** (Fund + Fix 2026-07-22): Personenbezogene Werte (`OPENCLAW_WARN_REPLY_TO`, s.u.) dürfen nicht mehr als Default im Quellcode landen — der Vorfall unten zeigt warum. `index.js` lädt jetzt `.env` per `dotenv` (leise, `quiet: true`, da Cron minütlich läuft) noch vor den anderen `require()`s, damit modul-level `process.env`-Reads die Werte sehen. `.env` ist gitignored; `.env.example` (Platzhalter, sicher zu committen) dokumentiert die nötigen Variablen. `README.md` „Setup" entsprechend erweitert.
- [x] **Fehlendes Zustellungsziel der isolierten Warn-Session** (Fund + Fix 2026-07-22, im selben PR #15 nachgezogen): Husterknupp meldete, dass ein CodeRabbit-Review auf `party-insights-shenanigans#60` weder Lock-Emoji noch Chat-Warnung erzeugte. Log-Analyse zeigte: der Listener hat `coderabbitai[bot]` korrekt als untrusted erkannt (kein Fehlverhalten, keine Code-Änderung), aber `sendWarning()` schlug beide Male, seit die isolierte Session oben live ist, mit `GatewayClientRequestError: Discord recipient is required` fehl — 100% Fehlerquote. Ursache: `--deliver` auf `agent:main:main` braucht keine weiteren Flags, weil diese Session aus normalem Gebrauch bereits ein gebundenes Discord-Ziel hat; die neue, nie zuvor genutzte `gh-warnings`-Session hat kein solches Ziel. Fix: `sendWarning()` hängt jetzt immer ein explizites `--reply-channel`/`--reply-to` an (`OPENCLAW_WARN_REPLY_CHANNEL`/`OPENCLAW_WARN_REPLY_TO`). Das fehlende Lock-Emoji auf dem Review selbst ist dagegen keine Regression, sondern eine GitHub-API-Grenze: Reviews (im Gegensatz zu Issue-/Inline-Review-Kommentaren) haben keinen REST-Reactions-Endpunkt (seit PR #18 lassen sie sich per GraphQL `addReaction` locken).
- [x] **Isolierte Session für Fremden-Warnungen** (Fund + Fix 2026-07-19): Auf `party-insights-shenanigans#46` warnte der Listener korrekt vor `coderabbitai[bot]` (untrusted) und schickte nie einen „bitte adressieren"-Auftrag — trotzdem committete der Agent 105 Sekunden nach CodeRabbits Review genau die von ihr benannte Korrektur, weil die (inhaltsleere) Warnung auf derselben Session lief, die gerade mitten in der Arbeit an genau diesem PR steckte. Der laufende Task-Kontext hat zum eigenständigen Nachschauen und Handeln verleitet, nicht die Warnnachricht selbst. Fix: `sendWarning()` in `openclaw-adapter.js` pinnt Warnungen fest auf einen separaten Session-Key (`OPENCLAW_WARN_SESSION_KEY`, Default `agent:main:gh-warnings`) statt `agent:main:main` — gleicher Agent/gleiche Tools, aber kein geteilter Task-Kontext mehr. Löst NICHT die fehlende Tool-Beschränkung (dieselbe Session könnte weiterhin committen, wenn sie es wollte) — das bräuchte einen echten separaten Agenten mit eingeschränktem Toolset, zurückgestellt bis/falls es erneut vorkommt. Regressionstests in `openclaw-adapter.test.js` und `index.test.js`.
- [x] **Lock auf untrauten Inline-Review-Kommentaren** (Fund + Fix 2026-07-17, PR #13): Fremde Inline-Kommentare wurden nur gewarnt, nie gelockt. Da der Notification-Thread bei jeder neuen PR-Aktivität wieder als ungelesen auftaucht, wurde derselbe Fremden-Kommentar mehrfach neu gewarnt (7 Warnungen für 3 echte CodeRabbit-Kommentare auf party-insights-shenanigans#56). `handlePrReviewCommentBatch` lockt jetzt auch Fremden-Kommentare — die Kommentar-ID stammt aus der API und ist niemals angreifer-kontrollierter Text, das Lock ist also risikofrei. Regressionstest aktualisiert.
- [x] **Selbst-Trigger-Schleife behoben** (Fund + Fix 2026-07-15): eigener Bot-Account (`arostovd`) wurde als „untrusted actor" gewarnt → Minuten-Schleife. `SELF_ACTOR`-Erkennung überspringt eigene Events still, markiert Thread aber gelesen. Regressionstest.
- [x] **Batch-Verarbeitung Inline-Review-Kommentare** (Issue #8, Fix 2026-07-15): gebündelter Review verlor alle Kommentare außer dem neuesten. `handlePrReviewCommentBatch` holt alle, filtert pro Autor, lockt jeden, schickt einen Event, markiert Thread erst am Ende gelesen. 8 neue Tests.
- [x] **Happy-Path-Stille strukturell statt modellseitig erzwungen** (Fund + Fix 2026-07-18, PR #14): die ursprüngliche Kanalregel (Zusammenfassung mit Link in Discord) sollte durch vollständige Stille für Happy-Path-Events ersetzt werden. Der erste Versuch bat das Modell, den Turn mit `NO_REPLY` zu beenden — funktionierte nicht zuverlässig, da die Direktsession (`agent:main:main`) das Suppression nur bei einer *reinen* Silent-Token-Antwort greifen lässt, nicht wenn das Modell zuvor sichtbaren Text schreibt. Fix: `sendEvent(text, { deliver: false })` lässt `--deliver` beim `openclaw agent`-Aufruf ganz weg, wodurch die Zustellung strukturell entfällt statt von Modell-Compliance abzuhängen. `deliver` defaultet auf `true` (Warnungen bleiben unverändert).
- [x] **Kanalregel in Happy-Path-Messages** (2026-07-15, seit 2026-07-18 durch vollständige Stille ersetzt, siehe Eintrag oben): ausführlich auf GitHub, in Discord nur Zusammenfassung mit Link — spart Tokens.
- [x] `subject.actor.login` → Actor muss aus URL nachgeladen werden (`resolveActor`)
- [x] Cron PATH-Fix (`run.sh` Wrapper mit korrektem PATH)
- [x] Trigger-Primitive: `openclaw system event` verworfen (puffert nur bis zum nächsten Heartbeat) → `openclaw agent --session-key ... --deliver` (synchroner Turn, live validiert 2026-07-14)
- [x] Lock-Erwerb in allen `run`-Tests verifiziert
- [x] `DEBUG`-Flag: `markThreadRead` im Debug-Modus übersprungen
- [x] PR Inline Review Comment (`author` + `latest_comment_url=null`) live validiert; Fallback via `/pulls/{n}/comments` + `/pulls/comments/{id}/reactions`
- [x] `reason=assign` ohne Type-Guard (gilt für Issue und PullRequest)
- [x] `author` + `Issue` → `comment` (war vorher `unknown`)
- [x] `buildEventMessage` für `issue`: `subject.type` in Message (`Work on Issue/PullRequest #N`)
- [x] **Sticky `reason=assign`/`review_requested` bei Folgekommentaren** (Fund 2026-07-14, live A/B-Test): `classifyNotification` + `resolveActor` unterscheiden jetzt via `isActuallyAComment()` zwischen echter Zuweisung und Folgekommentar auf einem bereits zugewiesenen Thread.
- [x] **Lock bei `assign`/`review_requested` ohne echten Kommentar** (Fund + Fix 2026-07-14): `acquireLock` hat bei echten Zuweisungen fälschlich die Issue/PR-Nummer als Kommentar-ID behandelt → 404 gegen die reale API, Event ging verloren. Fix: Reaktion auf dem Issue/PR selbst (`/issues/{n}/reactions`) statt auf einem nicht existenten Kommentar. 3 Regressionstests, 40/40 grün.

---

## Debug-Prozess: Use-Case-Walkthrough

Für jedes Szenario:
1. Benjamin erstellt echtes GitHub-Event
2. Raw API-Response prüfen: `gh api notifications | python3 -c "import json,sys; [print(json.dumps(n, indent=2)) for n in json.load(sys.stdin)]"`
3. Script gegen live-API testen: `node -e "process.env.DEBUG='true'; require('./src/index').run();"`
4. Code anpassen falls nötig
5. Testcases nachziehen (reale API-Shapes als Fixtures)

## Szenario-Status (Validierung gegen echte API)

| Szenario | Status | Befund |
|----------|--------|--------|
| PR Inline Review Comment — einzeln (`author` + `latest_comment_url=null`) | ✅ validiert | GitHub setzt `latest_comment_url=null`; `/pulls/{n}/comments` funktioniert live |
| PR Inline Review Comment — gebündelter Review (mehrere Kommentare, Issue #8) | 🟡 Unit-getestet | Batch-Handling umgesetzt + 8 Tests; Live-Validierung mit echtem Multi-Kommentar-Review steht noch aus |
| @-Mention (`mention`) | ✅ validiert | Kommentar mit @-Ping → binnen einer Minute abgeholt, auf GitHub reagiert (siehe party-insights-shenanigans#50) |
| Issue-Zuweisung, echte Erstzuweisung (`assign`) | ✅ validiert | Live A/B-Test 2026-07-14 (unassign + reassign vs. Folgekommentar); Lock-Fix bestätigt über Regressionstests |
| Folgekommentar auf zugewiesenem Issue (sticky `reason=assign`) | ✅ validiert | Live bestätigt 2026-07-14: Kommentar auf Issue #1 wurde korrekt als `comment`, nicht als `issue` klassifiziert |
| Thread-Antwort (`reason=comment`) | ⬜ offen | Noch nicht eindeutig live von obigem Fall unterschieden bestätigt — siehe [#4](https://github.com/Husterknupp/hotel-metropol-incubator/issues/4) |
| PR Review Request (`review_requested`) | ⬜ offen | Noch kein echter Review-Request live getestet — siehe [#4](https://github.com/Husterknupp/hotel-metropol-incubator/issues/4) |

---

## Quellen

- Issue #1 (Ursprungs-Feature-Request): https://github.com/Husterknupp/hotel-metropol-incubator/issues/1
- PR #2 (geschlossen): https://github.com/Husterknupp/hotel-metropol-incubator/pull/2
- PR #3 (aktueller MVP-Stand): https://github.com/Husterknupp/hotel-metropol-incubator/pull/3
- Issue #4 (Live-Validierung `review_requested` + `reason=comment`): https://github.com/Husterknupp/hotel-metropol-incubator/issues/4
- Issue #5 (Flock-Guard, low priority): https://github.com/Husterknupp/hotel-metropol-incubator/issues/5
- Issue #6 (Fehler-Sichtbarkeit auf GitHub): https://github.com/Husterknupp/hotel-metropol-incubator/issues/6
- Issue #7 (Async `sendEvent` + Fehler-Signal + Ack-Reaktion): https://github.com/Husterknupp/hotel-metropol-incubator/issues/7
- Issue #8 (Batch-Verarbeitung Inline-Review-Kommentare): https://github.com/Husterknupp/hotel-metropol-incubator/issues/8
