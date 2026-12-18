# CLAUDE.md

## Teil 1 — Konventionen (portfolio-weit)

### Vor der Arbeit

Klon-Aktualität prüfen — Standard-Branch ermitteln, nicht `main` annehmen:

```bash
B=$(git ls-remote --symref origin HEAD | sed -n 's|^ref: refs/heads/\([^[:space:]]*\).*|\1|p')
git fetch origin "${B:?Standard-Branch nicht ermittelbar}" &&
  git rev-list --count HEAD..FETCH_HEAD
```

Drei Server im Portfolio heissen ihren Standard-Branch `master`
(`openlex-mcp`, `swiss-courts-mcp`, `swisstopo-mcp`); dort scheitert ein fest
verdrahtetes `origin/main` mit «couldn't find remote ref main». Wer das für ein
Netzproblem hält, arbeitet weiter auf genau dem veralteten Klon, vor dem dieser
Absatz warnt. Den `:?`-Schutz nicht weglassen: Bei leerem `B` fetcht git still
den Remote-HEAD und endet mit 0.

Ein veralteter Klon erzeugt eine rote CI, deren Ursache nicht im Diff steht.
Am 3.8.2026 zweimal passiert — beide Male fehlten genau die Commits, die
das Gate einführten, an dem der Branch scheiterte.

Gates lokal fahren, mit der GEPINNTEN ruff-Version aus der CI. Eine andere
Version meldet Abweichungen, die niemand verursacht hat.

### Tests

Gegenprobe ist Pflicht. Ein Test, der grün bleibt, wenn man die
Implementierung entfernt, prüft nichts. Jede neue Zusicherung einzeln
neutralisieren und zeigen, dass genau die zugehörigen Tests fallen.

Zwei Fallen, die beide grün blieben:

- Eine Fake-Uhr, die nur beim Schlafen vorrückt, kann eine Zusicherung über
  echte Zeit nicht widerlegen.
- `monkeypatch.setattr(modul.asyncio, "sleep", ...)` greift ins Modul
  `asyncio` selbst und entschärft die Mechanik im ganzen Prozess. Patche
  einen Modul-Alias (`_sleep = asyncio.sleep`), nicht das fremde Modul.

Handgeschriebene Fixtures kodieren die Annahme des Autors und können sie
nicht widerlegen. Mindestens eine aufgezeichnete Antwort pro externem
Endpunkt, mit Aufnahmedatum.

### Wenn etwas rot ist

Roter Live-Test: erst die Quelle abfragen, dann einordnen. Nicht aus der
Fehlermeldung schliessen. Am 3.8.2026 hiess "nicht gefunden" nicht, dass der
Datensatz weg war, sondern dass die Quelle die Schreibweise ihrer Kopfzeile
gewechselt hatte — vier von sechs Datensätzen produktiv kaputt, alle
Unit-Tests grün.

**Ein 4xx ist kein Nein.** Am 29.8.2026 antwortete `past-publications` in
`swiss-procurement-mcp` auf jede Publikation mit Losen mit HTTP 400. Daraus war
geschlossen worden, die Quelle verweigere diese Auskunft; der Befund stand
datiert im Fixture-Nachweis, ein Test bestätigte ihn, alles blieb grün. Die
Spec desselben Endpunkts führt einen als *optional* deklarierten Parameter
`lotId` — für Publikationen mit Losen ist er Pflicht. Mit ihm antwortet
dieselbe Publikation mit 200. Ein Projekt trug sieben Vorgängerpublikationen,
die der Server als «Quelle nicht erreichbar» wegwarf.

Drei Handgriffe daraus:

- **Die Parameterliste der Spec durchgehen, bevor ein Statuscode eingeordnet
  wird.** «Optional» heisst dort oft «optional für die Mehrheit».
- **Einer deterministischen Absage keinen Wiederholungsrat geben.** «Nicht
  erreichbar, bitte später erneut» ist bei einem 400 falsch und liest sich für
  das Modell wie eine Störung. Den Status mitführen und den fehlenden
  Parameter benennen — den Status, nicht den Antwortkörper.
- **Beide Antworten aufzeichnen, mit und ohne den Parameter.** Eine
  Aufzeichnung nur des Fehlschlags kann nicht zeigen, dass er vermeidbar war;
  dass nur der 400er aufgezeichnet war, ist der Grund, warum der falsche
  Befund nicht auffiel.

**Und ein 403 ist gar keine Auskunft.** Am 29.8.2026 sollten für 42 Repos die
Dependabot-Labels nachgemessen werden. Alle 13 Abfragen des ersten Stapels
kamen zurück als:

```
Failed to find label: API rate limit already exceeded for user ID 8864492.
```

Der gefährliche Teil steht vorn: Das Werkzeug verpackt eine Sperre als
Fund-Fehlschlag. Wer die Zeile überfliegt oder nur auf ein leeres Ergebnis
prüft, zählt 39 Repos als «Label fehlt» und hat seine eigene Erschöpfung
gemessen. Das Limit hängt am Konto, nicht am Repo — derselbe Vormittag hatte
es mit 42 eröffneten und 42 gemergten PRs verbraucht.

Das ist der Absatz darüber, andersherum gelesen: dort war ein 400 eine echte,
wiederholbare Antwort und galt als Störung; hier ist eine Störung als Antwort
verpackt. Entscheidend ist nie der Statuscode, sondern ob die Quelle überhaupt
geantwortet hat.

- **Positivkontrolle im selben Repo.** Ein «nicht gefunden» wird erst dadurch
  zur Messung, dass eine gleichzeitige Abfrage etwas findet.
- **Die Messung entlang der Sperre teilen.** `raw.githubusercontent.com` ist
  ein CDN und nicht die REST-API. Um 11:19:27 UTC lieferte es für
  `register-mcp` HTTP 200, während die Label-Abfrage desselben Repos in
  derselben Minute die Sperre meldete. Alle 42 `dependabot.yml` kamen so
  durch, während die Label-Hälfte stand.
- **Hier stand «Am Token vorbei geht es nicht». Das ist falsch, und es war der
  teuerste Satz dieser Datei.** Am 19.9.2026 nachgemessen: Ein schlichtes
  `curl` auf `api.github.com` geht durch den Agent-Proxy und kommt
  **authentifiziert** heraus. `api.github.com/user` liefert `malkreide`,
  `api.github.com/rate_limit` meldet `core: limit=15000` — das ist kein
  anonymes Kontingent. Am 12.12.2026 mit denselben Werten bestätigt.

  Was der Proxy wirklich tut, ist nicht sperren, sondern **auf die
  konfigurierten Repos begrenzen** — genauer: auf die repo-förmigen
  API-Routen der konfigurierten Repos. Geprüft und mit 200 beantwortet wurden
  am 19.9. und erneut am 12.12.2026:

  ```bash
  curl -sS https://api.github.com/repos/<owner>/<repo>/branches/main
  curl -sS https://api.github.com/repos/<owner>/<repo>/rulesets
  curl -sS https://api.github.com/repos/<owner>/<repo>/labels/<name>
  curl -sS https://api.github.com/rate_limit
  curl -sS https://api.github.com/user
  ```

  **«Auf die Repos begrenzt» heisst nicht «alles zu diesen Repos».** Am
  12.12.2026 fiel die HTML-Seite des **eigenen** Repos,
  `github.com/<owner>/<repo>/labels`, mit 403. Zurück kam keine HTML-Seite,
  sondern die JSON-Absage «sessions are bound …», die unten zitiert ist. In der
  anderen Richtung liefert `raw.githubusercontent.com` auch für ein **nicht**
  konfiguriertes Repo 200 (`register-mcp`, `main/README.md`): Das CDN ist nicht
  begrenzt. Ob dabei ein Token mitgeht, sagt dieser 200 nicht, denn
  `register-mcp` ist öffentlich.

  **Repo-eigen heisst dabei nicht «geht».** Der Proxy entscheidet über die
  *Route*, das Token über die *Berechtigung* — zwei Schichten, und beide
  können nein sagen. `repos/<owner>/<repo>/branches/main/protection` liegt auf
  einer erlaubten Route und fällt trotzdem:

  ```
  403 Resource not accessible by integration
  ```

  Das ist die Token-Schicht, nicht der Proxy. Die Absagen lassen sich am Text
  auseinanderhalten — «not accessible by integration» kommt von GitHub, die
  zwei Texte unten («sessions are bound …», «GitHub access to this repository
  is not enabled …») kommen vom Proxy. Wer sie verwechselt, hält eine
  Berechtigungsgrenze für eine Proxy-Sperre und sucht einen Umweg, den es
  nicht braucht, oder umgekehrt. Aufgedeckt von einem
  Codex-Review auf PR #125 (P2), nachdem hier pauschal «repo-eigene Pfade
  antworten mit 200» gestanden hatte — im selben Commit, der den 403 auf
  `protection` schon dokumentierte.

  Ein Pfad, der keine Repo-Route ist, fällt dagegen mit 403 und dieser
  Meldung — für `api.github.com/octocat` am 19.9. und am 12.12.2026 wörtlich
  gleich, für die HTML-Seite `github.com/<owner>/<repo>/labels` am 29.8. und
  am 12.12.2026:

  ```
  This GitHub API path is not available: sessions are bound to their
  configured repositories. Use repository-scoped endpoints
  (repos/{owner}/{repo}/...).
  ```

  Sie ist also keine Sackgasse, sondern eine **Wegbeschreibung** — und sie
  stand die ganze Zeit da. Gelesen wurde sie als zweite Variante desselben
  Neins.

  **Ein fremdes Repo bekommt eine dritte Absage.** Am 12.12.2026 antworteten
  `repos/malkreide/register-mcp/branches/main` und `…/labels` beide mit 403:

  ```
  GitHub access to this repository is not enabled for this session. If this
  session has an add_repo tool (it may be a deferred tool that has to be
  loaded first), use it to request access to the repository you need, then
  retry. […]
  ```

  Hier stand, die Meldung «GitHub access is not enabled for this session»
  tauge nicht als Beschreibung des heutigen Verhaltens. Das ist widerlegt, in
  abgewandelter Form: Am 29.8. endete der Satz mit «An org admin must connect
  the Claude GitHub App for this organization» (auf welchem Pfad, ist nicht
  festgehalten), heute nennt er das Repository und verweist auf `add_repo`
  statt auf einen Admin. Die Messung vom 19.9. enthielt keinen Pfad eines
  fremden Repos; das erklärt wahrscheinlich, warum der Text damals nicht kam.
  Belegt ist es nicht.

  **`add_repo` schaltet frei, aber nur mit `access: "push"`.** Am 13.12.2026
  ausprobiert, mit denselben Anfragen auf `register-mcp` und dazu
  `labels/dependencies`:

  | Zeitpunkt (UTC) | `branches/main`, `labels`, `labels/dependencies` |
  |---|---|
  | 16:19, vorher | 403 vom Proxy |
  | 16:19, nach `add_repo` mit der Vorgabe `read` | 403 vom Proxy, unverändert |
  | 16:55, nach `add_repo` mit `access: "push"` | 200, mit `x-github-request-id` |

  Mit `read` hängt `add_repo` ein öffentliches Repo gar nicht an. Die Antwort
  lautet `status: read_available`: Lesen per git laufe ohnehin über den
  git-Proxy. Das stimmt — `git ls-remote` ging schon vorher —, der API hilft
  es aber nicht. Erst `push` hängt das Repo mit Zugangsdaten an
  (`status: appended`); die erste Messung danach ging durch. `push` gibt der
  Session für ihren Rest Schreibrecht auf das Repo. In dieser Umgebung lief der
  Aufruf erst nach ausdrücklicher Freigabe durch den Menschen; der erste
  Versuch wurde abgelehnt.

  Danach gelten dieselben zwei Schichten wie beim eigenen Repo.
  `register-mcp/branches/main/protection` antwortete mit 403 «Resource not
  accessible by integration», jetzt mit GitHub-Kopfzeile: Das ist die
  Token-Schicht, nicht mehr der Proxy.

  Durchschaubar ist ein angehängtes Repo damit nur zum Teil. `register-mcp`
  meldet `protected: true`, aber `rulesets` (auch mit `includes_parents=true`)
  und `rules/branches/main` liefern leere Listen: Der Schutz dort kommt nicht
  aus einem Ruleset, sondern aus dem klassischen Branch-Schutz. Die
  Ruleset-Abfrage aus Teil 2 trägt nur in Repos, die ihren Schutz über
  Rulesets führen.

  Einen Teil des klassischen Schutzes zeigt aber schon `branches/<branch>`,
  im Feld `protection`; oben wurde diese Antwort nur auf `protected` gekürzt.
  Am 13.12.2026, 17:01 UTC:

  | Repo | `protection.enabled` | `protection.required_status_checks` |
  |---|---|---|
  | `register-mcp` (klassischer Schutz) | `true` | `enforcement_level: off`, keine Kontexte |
  | `swiss-environment-mcp` (Ruleset mit fünf Pflicht-Checks) | `false` | `enforcement_level: off`, keine Kontexte |

  Die zweite Zeile ist die Kontrolle: Das Feld kennt nur den klassischen
  Schutz, Rulesets erscheinen dort nicht. `register-mcp` hat also klassischen
  Schutz, aber **keine** Pflicht-Checks. Gesehen ist damit nur der leere Fall;
  dass eingetragene Kontexte dort auftauchen, ist an keinem Repo gemessen. Den
  Rest des klassischen Schutzes zeigt nur `protection`, und das antwortet mit
  403: Review-Pflicht, Geltung für Admins, Force-Push und Löschen bleiben
  verborgen.

  Ein Merge-Versuch («Bei einem blockierten PR nennt der Merge-Versuch den
  Blocker») kam am 13.12. nicht in Frage. `register-mcp` hatte keinen offenen
  PR, und ohne Pflicht-Checks könnte ein Versuch tatsächlich mergen. Gefahrlos
  wäre er nur mit einer falschen `sha` im Aufruf, die das Mergen verhindert.
  Ob die Absage dann noch den Schutz nennt oder nur die SHA, ist nicht
  ausprobiert.

  Drei Absagen, zwei Absender — Stand 12.12.2026:

  | Text beginnt mit | Absender | Fall | `x-github-request-id` |
  |---|---|---|---|
  | `Resource not accessible by integration` | GitHub (Token) | erlaubte Route, fehlende Berechtigung | vorhanden |
  | `GitHub access to this repository is not enabled` | Proxy | fremdes Repo, nicht mit `push` angehängt | fehlt |
  | `This GitHub API path is not available` | Proxy | keine Repo-Route | fehlt |

  Die Kopfzeile ist das zweite Merkmal für den Fall, dass sich ein Text
  ändert: GitHub setzt sie, der Proxy nicht. Positivkontrolle war eine
  200er-Antwort derselben Minute, die sie trug. Nur prüfen, ob sie da ist,
  nicht ihren Wert ausgeben.

  **Bei `curl -D -` ist die erste Statuszeile die des Proxys.** Sie lautet
  `200 Connection established` und gehört zum Tunnel, nicht zu GitHub. Wer nur
  sie liest, misst für jede Anfrage 200. Am 12.12.2026 so passiert und nur
  bemerkt, weil `protection` damit plötzlich «200» hatte, Sekunden nach dem
  403 derselben Abfrage. Massgeblich ist die letzte Statuszeile, oder gleich
  `-w '%{http_code}'`.

  **Was das praktisch ändert:** Fehlt eine Auskunft im MCP-Werkzeug, heisst das
  nicht, dass sie unerreichbar ist. Erst den Pfad direkt probieren. Und die
  `X-RateLimit`-Frage unten hat damit eine Antwort — `rate_limit` nennt
  Topf, Limit und Reset-Zeitpunkt, statt sie aus Beobachtungszeitpunkten zu
  schätzen.
- **Die Sperre gilt nicht dem Dienst, sondern dem Zugangspfad.** Unmittelbar
  nachdem eine Abfrage der Checks eines PR sauber durchlief, meldete die
  Label-Abfrage weiter die Sperre. Von einem blockierten Werkzeug also nicht
  auf «GitHub ist zu» schliessen — und umgekehrt eine gelungene Abfrage nicht
  als Entwarnung für die gesperrte nehmen.

Wann die Sperre fällt, geben diese Beobachtungen nicht her. Die Meldung nennt
keinen Zeitpunkt, und Kopfzeilen mit einem Reset-Zeitpunkt lagen nicht vor.
Belegt sind drei gesperrte Zeitpunkte — 11:14, 11:16 und 11:19 UTC. Wer daraus
eine Dauer macht, hat sie erfunden.

Hier stand, die `X-RateLimit`-Kopfzeilen seien hinter dem Proxy nicht zu sehen.
Für schlichtes `curl` stimmt das heute nicht: Am 12.12.2026 kamen
`x-ratelimit-limit`, `-remaining`, `-reset` und `-resource` durch den Proxy
(geprüft nur, ob sie da sind). Ob der Proxy sie am 29.8. ebenso durchliess, ist
nicht gemessen — abgefragt wurde damals über ein Werkzeug, dessen Meldung keine
Kopfzeilen mitgibt.

**Dieselbe Falle bei einer Konfigurationsoption: die Vorgabe lesen, bevor man
einen Schlüssel für wirkungslos hält.** Am 29.8.2026 fielen die
`labels:`-Zeilen aus den `dependabot.yml` des Portfolios, begründet mit
«Dependabot legt Labels nicht an». Eine Messung danach zeigte, dass
`dependencies` in 36 von 42 Repos sehr wohl existiert, 35 davon mit GitHubs
Standardbeschreibung. Das las sich zuerst wie ein Beleg, dass die Aktion
falsch war.

Die Optionsreferenz kehrt es um:

```
Dependabot creates these default labels automatically, as necessary in
your repository.

If you define more than one package manager, an additional label for the
ecosystem or language is added to each pull request.

The labels specified are used instead of the default labels.
```

Ohne `labels:` vergibt Dependabot also `dependencies` — und, sobald mehr als
ein Paketmanager deklariert ist, zusätzlich ein Ökosystem-Label — und legt sie
selbst an; eine eigene Liste **ersetzt** diesen Satz, und «if any of these
labels is not defined in the repository, it is ignored». Die Zeile war nicht
wirkungslos — sie tauschte einen sich selbst pflegenden Vorgabesatz gegen eine
starre Liste.

**Die Bedingung nicht weglassen.** Bei nur einem Paketmanager steht das
Ökosystem-Label gar nicht zu; wer es dort trotzdem erwartet, schreibt genau
den Fehlbefund auf, gegen den dieser Abschnitt geschrieben ist — der Abschnitt
liefe an sich selbst vorbei. Im Portfolio deklariert jede `dependabot.yml`
zwei (`pip` und `github-actions`), die Bedingung ist hier also überall
erfüllt; anderswo nicht unbedingt. Aufgefallen ist die fehlende Bedingung
nicht beim Schreiben, sondern durch einen Codex-Review auf
`swiss-environment-mcp` PR #113 — vierzehn Sekunden vor dem Merge desselben
PR.

Was das kostet, ist an `openlex-mcp` gemessen: zwei Ökosysteme deklariert,
also stünden `dependencies` **und** ein Ökosystem-Label zu; vorhanden ist nur
das erste, `github-actions` und `github_actions` fehlen beide (Kontrolle `bug`
vorhanden). `register-mcp` ist die Gegenprobe: dort existieren alle vier
deklarierten Namen mit handgeschriebener Beschreibung, die Liste ist gewollt
und vollständig.

**Dreimal falsch eingeordnet, in drei Richtungen.** Erst die Zeile für bloss
wirkungslos gehalten. Dann die gefundenen Labels für einen Widerspruch. Dann,
auf denselben Fund gestützt, einen richtigen PR geschlossen mit dem Argument,
das Label existiere ja — obwohl es existiert, *weil* die Vorgabe es anlegt.
Der dritte Fehler ist der teuerste, weil er wie eine Messung aussah.

Was die Messung **nicht** hergibt: wer die 36 Labels angelegt hat. Die
Referenz sagt, Dependabot tue es; die Objekt-IDs liegen aber so dicht
beieinander, dass sie eher aus einem Stapellauf stammen. Beides passt zum
Befund, keines ist belegt — die Herkunft blieb ungemessen.

Beim Aufräumen gilt deshalb dieselbe Frage wie bei `lotId`: Was ist die
*Vorgabe*, wenn man das Ding weglässt — nicht bloss, ob der aktuelle Wert
etwas bewirkt.

**`results[0]` ist nur so verlässlich wie die Zusicherung danach.** Pinnt die
Abfrage einen bekannten Datensatz, ist der erste Treffer eine Drift-Wache und
in Ordnung. Hängt die Zusicherung dagegen davon ab, *welche* Variante die
Quelle heute zuoberst hat, prüft der Test den Tag: am 25.8.2026 rot, weil die
neueste Zürcher Publikation zufällig Lose hatte, am 26.8. grün, ohne dass sich
etwas geändert hätte. Den Fall gezielt wählen und beide Zweige fahren.

PR ohne jeden Check ist selten ein Repo ohne CI, meistens ein
Merge-Konflikt: GitHub berechnet dafür keinen Merge-Commit und startet nichts.

**Bei einem blockierten PR nennt der Merge-Versuch den Blocker, jede Ableitung
rät.** `mergeable_state: blocked` bei grüner CI heisst: ein required Kontext
fehlt oder steht nicht auf grün. Welcher, sagt die Einstellung — und die sperrt
der Agent-Proxy mit HTTP 403, ein MCP-Werkzeug dafür gibt es nicht. (Ganz
verschlossen ist sie nicht mehr: Rulesets sind abfragbar, siehe Teil 2, und
beim klassischen Schutz zeigt `branches/<branch>` die Pflicht-Checks, siehe
oben bei `add_repo`.) Der Ausweg ist nicht Indizienarbeit, sondern ein
Merge-Versuch über die API:

```
PUT /repos/<owner>/<repo>/pulls/<n>/merge
405 Required status check "Codex hat diesen Head geprueft" is expected.
```

Der Name steht dort wörtlich so, wie er in der Branch Protection eingetragen
ist. Scheitert der Versuch, kostet er nichts.

Am 24./25.9.2026 über drei Repos vermessen, nachdem ein Gate-Workflow entfernt
worden war und seinen required Kontext ohne Berichterstatter zurückliess:

| Repo | eingetragener Kontext | Art |
|---|---|---|
| `register-mcp` | `Codex hat den PR angesehen` | Check-Run |
| `srgssr-mcp` | `review-abgeschlossen` | Check-Run |
| `fedlex-mcp` | `Codex hat diesen Head geprueft` | Check-Run |

Der Eintrag für `register-mcp` ist überholt. Am 13.12.2026 trug `main` dort
keine Pflicht-Checks mehr: `branches/main` meldet unter
`protection.required_status_checks` `enforcement_level: off` und keine
Kontexte (siehe oben bei `add_repo`). Wann der Kontext gestrichen wurde, ist
nicht gemessen. `srgssr-mcp` und `fedlex-mcp` sind nicht nachgemessen.

**Warum Ableiten hier systematisch fehlgeht.** GitHub nimmt als Check-Run-Name
den **Job**-Namen, nicht den des Workflows. Zwei der drei Kontexte enthalten die
Zeichenfolge «codex-gate» nicht, obwohl sie aus `codex-gate.yml` stammen; wer in
den Einstellungen danach sucht, findet nichts und hält die Regel für abwesend.
Trug der Job kein `name:`, nimmt GitHub die Job-ID — daher `review-abgeschlossen`.

Zwei Fehlschlüsse sind dabei belegt, beide aus **einer** Beobachtung gezogen:

- Aus einem Commit-Status auf den required Kontext geschlossen. In `fedlex-mcp`
  stand der Status `codex-gate` auf dem Head auf `success` und blockierte
  nichts, während der fehlende Check-Run den Merge hielt. Am Kontroll-PR waren
  beide rot — dort ist nicht zu unterscheiden, welcher von beiden eingetragen
  ist. Genommen wurde der auffälligere.
- Aus einer Check-Run-Liste auf den required Kontext geschlossen. Die Liste
  zeigt, was **berichtet** wurde; eingetragen sein kann ein Name, der gerade
  gar nicht erscheint. Genau das ist der Fall, um den es geht.

**Ein Vorbehalt, der zur Methode gehört:** Die Absage nennt immer nur den
**ersten** fehlenden Kontext. Ist ein zweiter eingetragen, zeigt ihn erst der
nächste Versuch. Nach jeder Änderung an der Einstellung also erneut versuchen,
bis der Merge durchgeht oder ein neuer Name fällt.

Die Kosten der Ableitung sind gemessen: ein Arbeitstag, an dem der PR-Text den
falschen Namen trug und in den Einstellungen nach einer Zeichenfolge gesucht
wurde, die dort nicht steht.

### Wenn zwei Agenten dasselbe tun

Vor dem Anlegen eines Branches mit vorgegebenem Namen prüfen, ob es ihn schon
gibt:

```bash
git ls-remote --heads origin claude/<name> | wc -l
```

Steht dort `1`, arbeitet jemand anderes daran — mit Schreibrecht auf denselben
Ref.

Ein PR mit leerem Diff wird geschlossen, nicht gemergt. Der Test ist
`get_files` auf dem PR: kommt `[]` zurück, ändert er nichts. Ein grüner Check
sagt dazu nichts — die CI prüft den Head, nicht die Differenz zur Basis.

Am 21.8.2026 liefen zwei Sessions dieselbe Aufgabe über 45 Repos, auf den
Branches `claude/codex-review-audit-templates-9sn6mx` und
`claude/codex-review-audit-7ioh56`. Wo die eine zuerst nach `main` kam, wurde
`main` in den Branch der anderen gemergt und der add/add-Konflikt zugunsten
von `main` aufgelöst. Übrig blieben 14 PRs, die durch sämtliche Gates grün
liefen und nichts enthielten; sie wurden gemergt und hinterliessen leere
Merge-Commits. Mit den zwei Folge-PRs, die aus demselben Grund gegenstandslos
waren, waren 16 der 59 PRs jenes Tages reine Reibung.

Dieselbe Klasse wie der handgeschriebene Stub, der denselben Feldnamen annahm
wie der Code: Nichts ist rot, weil nichts geprüft wird, worauf es ankommt.

## Teil 2 — dieses Repo

**ruff:** genau eine Quelle — der exakte Pin im `[dev]`-Extra von
`pyproject.toml`. Ein Install des Extras reicht also, lokal wie in der CI.
Die Nummer steht hier bewusst **nicht**: Sie stand es, und der Abschnitt, der
«genau eine Quelle» verspricht, war damit selbst die zweite. Am 18.9.2026 nannte
er `0.16.3`, während `pyproject.toml` nach zwei Dependabot-Bumps auf `0.16.5`
stand — ausgerechnet der Absatz, der vor ruff-Versionsdrift warnt, war
abgedriftet. Wer die aktuelle Zahl braucht, liest sie dort:

```bash
grep 'ruff==' pyproject.toml
```

Keine zweite Version in die Workflows schreiben: ein solcher Schritt läuft
nach dem Install und überstimmt den Pin still — er stand hier an zwei Stellen,
in den Jobs `test` und `lint` (`test_dependencies.py` hält beides fest). Eine
`.pre-commit-config.yaml` gibt es nicht.

**Und nicht das `ruff` aus dem `PATH` nehmen.** Ein älteres früher im `PATH`
schlägt den Pin, ohne etwas zu melden. `ruff --version` zu prüfen reicht dafür
nicht — es sagt, welches gewinnt, aber nicht, dass das falsche gewinnt. Den
Interpreter entscheiden lassen; in der CI gibt es nur das eine ruff, lokal
nicht, deshalb steht dort `ruff` und hier `python -m ruff`:

```bash
python -m ruff --version      # muss die Zahl aus pyproject.toml sein
python -m ruff check src/ tests/ scripts/
```

Am 18.9.2026 lag in dieser Umgebung `ruff 0.15.8` vor dem damals gepinnten
`0.16.4`; `ruff format --check` meldete prompt eine Abweichung, die mit dem
richtigen Binary verschwand. Auch der Installationsausgabe nicht glauben:
`pip install -e ".[dev]"` lud sichtbar `ruff-0.16.5` herunter und schrieb in
dieselbe Zusammenfassung `ruff-0.16.4`. Gemessen wird mit
`python -m ruff --version`, nicht mit dem, was pip behauptet.

**Gates, wörtlich aus der CI** (Job `test`, dazu `lint` mit denselben zwei
ruff-Schritten plus dem Versions-Sync):

```bash
ruff check src/ tests/ scripts/
ruff format --check src/ tests/ scripts/
python -m py_compile src/swiss_environment_mcp/server.py src/swiss_environment_mcp/api_client.py
python -c "from swiss_environment_mcp.server import mcp; print('Import OK')"
python scripts/tool_snapshot.py check     # PYTHONPATH=src
pytest -m "not live" -v                   # PYTHONPATH=src
python scripts/check_version_sync.py
```

**Weitere Gates hängen an jedem PR, ausserhalb von `ci.yml`:**

- `security.yml` — gitleaks über History *und* Working Tree, Konfig
  `.gitleaks.toml`. Läuft immer.
- `image-size.yml` — baut das Image und bricht über einem Ceiling von
  **350 MB** ab (Audit SCALE-004). Läuft **nur**, wenn `Dockerfile`,
  `pyproject.toml` oder `src/**` im Diff sind.

### Die Required-Liste, direkt gelesen

**Sie ist abfragbar, und zwar die ganze Zeit gewesen.** Nicht über
`branches/main/protection` — das antwortet mit 403 «Resource not accessible by
integration», eine Grenze des App-Tokens — sondern über die **Rulesets**, und
moderne Branch Protection ist hier genau das:

```bash
curl -sS https://api.github.com/repos/<owner>/<repo>/rulesets
curl -sS https://api.github.com/repos/<owner>/<repo>/rulesets/<id>
```

Stand **14.11.2026** (gemessen 09:57 UTC; am 13.12.2026 nachgemessen, dieselben
Regeln und Kontexte) läuft hier genau **ein** Ruleset,
`enforcement: active`. Vererbte Rulesets aus der Organisation gibt es keine
(mit `?includes_parents=true` geprüft):

| Ruleset | gilt für | Regeln |
|---|---|---|
| `main` | `refs/heads/main` | `deletion`, `non_fast_forward`, required status checks (Liste unten, **strict**, nur aus GitHub Actions) |

Required auf `main` sind fünf Kontexte — genau die Jobs, die auf jedem PR
gegen `main` berichten:

```
gitleaks
lint
test (3.11)
test (3.12)
test (3.13)
```

**Grün auf einem alten Stand von `main` reicht nicht.** Die Regel trägt
`strict_required_status_checks_policy: true` (gemessen 13.12.2026, 10:07 UTC).
GitHub beschreibt den Parameter so:

```
Whether pull requests targeting a matching branch must be tested with the
latest code.
```

Im UI heisst er «Require branches to be up to date before merging»; ein PR
muss also auf dem neuesten Stand von `main` sein, bevor er gemergt werden kann.
Die Doku zu den Rulesets nennt das **die Vorgabe**: «This is the default
behavior for required status checks.» Dieselbe Frage wie bei `labels:` in
Teil 1 — was gilt, wenn man nichts einstellt. Ob hier jemand bewusst «strict»
gewählt hat, ist nicht festgehalten.

Am 14.11. stand der Parameter hier nicht, obwohl er damals vermutlich schon
galt: `updated_at` des Rulesets ist der 20.09.2026, 19:04 MESZ. Das trägt nur,
wenn `updated_at` jede Änderung an den Regeln erfasst; geprüft ist das nicht.

Wie das im Betrieb aussieht, zeigt der 12.12.2026:

| Zeit (UTC) | Schritt |
|---|---|
| 02.12., 00:07 | #156 (Dependabot, ruff) eröffnet, alle Checks grün |
| 12.12., 18:52:20 | #157 gemergt; #156 liegt damit hinter `main` |
| 18:52:32 | `main` per Merge-Commit in den Branch von #156 (`34669fe`, im Web angelegt, Text von «Update branch») |
| 18:52:38 | alle sechs Checks starten neu, auf dem neuen Head |
| 18:53:43 | #156 gemergt |

Ob GitHub den Merge ohne das Update verweigert hätte, ist nicht ausprobiert.
Der Ablauf passt zur Regel, belegt ist der Zusammenhang nicht.

**Die Kontexte sind an GitHub Actions gebunden.** Neben dem Namen (`context`)
trägt jeder der fünf Einträge `integration_id: 15368` (gemessen 13.12.2026).
Das ist die App `github-actions`: Alle fünf Check-Runs auf `8b0fef1`, dem
ersten Head von #158, melden `app.id` 15368. GitHub beschreibt den Parameter
so:

```
The optional integration ID that this status check must originate from.
```

Was bei anderer Herkunft geschieht, sagt die Doku zu den Rulesets: «If the
status is set by any other person or integration, merging won't be allowed.»
Ein gleichnamiger Kontext aus einer anderen Quelle erfüllt die Regel also
nicht, etwa ein Commit-Status `lint`, den jemand mit Schreibrecht über die API
setzt. Ausprobiert ist das nicht; so steht es in der Doku.

**Daneben `do_not_enforce_on_create: true`:** «Allow repositories and branches
to be created if a check would otherwise prohibit it.» Die Regel erfasst nur
`refs/heads/main`, und `deletion` verhindert, dass `main` verschwindet. Der
Parameter greift hier also nur, wenn `main` neu angelegt würde. Das ist
erschlossen, nicht ausprobiert. Eine Beschriftung im UI nennt die Doku dafür
nicht.

**Für den Stand der Checks die Check-Runs fragen, nicht den Commit-Status.**
`commits/<sha>/status` meldete auf demselben grünen Head (`8b0fef1`)
`state: pending` bei `total_count: 0` (13.12.2026). Diese Abfrage kennt nur
Commit-Status, und davon gibt es hier keinen; alle fünf Kontexte kommen als
Check-Run. «Pending» hiess dort «nichts gemeldet», nicht «CI läuft».
Massgeblich ist `commits/<sha>/check-runs`.

**Verlässlicher als die Ruleset-Liste ist die Abfrage pro Branch.** Sie liefert
die Regeln, die auf einem Branch tatsächlich greifen, gleich aus welchem Ruleset
sie stammen:

```bash
curl -sS https://api.github.com/repos/<owner>/<repo>/rules/branches/<branch>
```

Am 14.11.2026: `main` → 3 Regeln (`deletion`, `non_fast_forward`,
`required_status_checks`); `claude/bafu-hydrodaten-lindas-145zsg` → **0 Regeln**.
Die Liste der Rulesets sagt, was konfiguriert ist; diese Abfrage sagt, was auf
dem Branch ankommt, auf dem man gerade arbeitet.

**Was sich seit dem 19.9.2026 geändert hat.** Damals standen hier zwei Rulesets
und sieben Kontexte:

- **Die zwei `codex-gate`-Kontexte sind aus dem Ruleset `main` gestrichen.**
  Mit dem Workflow war weggefallen, was sie berichtete; als required Kontexte
  ohne Berichterstatter hätten sie jeden PR aufgehalten. Gestrichen hat sie ein
  Mensch — der Agent-Proxy sperrt diese Einstellung mit HTTP 403.
- **Das Ruleset `codex-gate` (Ziel `~ALL`) gibt es nicht mehr.** Es trug trotz
  seines Namens keinen Status-Check, sondern `deletion` und `non_fast_forward`
  auf sämtlichen Branches — den Force-Push-Stopp ausserhalb von `main`. Hier
  stand die Warnung, es beim Aufräumen nicht dem Namen nach mitzunehmen. Wann
  es verschwand und ob bewusst, ist nicht gemessen; belegt ist nur der Zustand
  vom 14.11.2026. Soll der Schutz zurück, muss ein Mensch das Ruleset in den
  Einstellungen neu anlegen.

**Fünf Dinge, die daraus folgen:**

- **Ein Kontext im Ruleset und der Name des Jobs, der ihn setzt, sind zwei
  Dinge.** Wer den Jobnamen ändert, ohne das Ruleset mitzuziehen, hinterlässt
  einen Kontext, der nie wieder berichtet — genau so hingen die zwei
  `codex-gate`-Zeilen bis zu ihrer Streichung in der Luft. Dasselbe gilt für
  die Quelle: Wer einen Job aus GitHub Actions in einen anderen Dienst
  verlegt, muss im Ruleset mit dem Namen auch `integration_id` ändern.
- **`image-size` ist nicht required.** Ein Doku-PR wird davon nicht gehalten,
  und das ist abgelesen statt erschlossen.
- **Es gibt keine `pull_request`-Regel**, also keine Genehmigungspflicht.
- **Jeder Merge nach `main` setzt alle anderen offenen PRs zurück.** Ein grüner
  PR, dessen Basis sich bewegt hat, ist nicht fertig, auch ohne Konflikt:
  Vor dem Merge kommt `main` in den Branch, und die fünf Kontexte laufen neu.
  Wer zwei PRs nacheinander mergt, wartet also zwischen den beiden eine ganze
  CI-Runde ab. Der Weg ist derselbe wie unten unter «Force-Push»:
  `git merge origin/main`, oder «Update branch» in der Standardform, das genau
  einen solchen Merge-Commit anlegt. Kein Rebase.
- **Arbeitsbranches sind ungeschützt.** Sie melden `protected: false`, und
  `rules/branches/<branch>` liefert für sie eine leere Liste. Dass Force-Push
  und Löschen dort durchgingen, ist daraus abgelesen, nicht mit einem
  Force-Push ausprobiert.

**Und die Lehre ist die unangenehme.** Dieser Abschnitt hat drei PRs lang
behauptet, die Liste sei nicht abzulesen — geschlossen daraus, dass das
MCP-Werkzeug den Endpunkt nicht anbietet. Das ist derselbe Fehler wie «ein 403
ist gar keine Auskunft» in Teil 1, nur in der Variante «ein fehlendes Werkzeug
ist keine Aussage über die Quelle». Der indirekte Weg oben hat am Ende das
richtige Ergebnis gebracht, zweimal falsch abgebogen und mehrere Stunden und
drei Review-Runden gekostet. Zuerst fragen, ob die Quelle direkt antwortet.

**Force-Push: auf `main` gesperrt, auf Arbeitsbranches nur noch Konvention.**
Am 19.9.2026 endete ein Rebase auf einem Arbeitsbranch an der Sperre — #124 war
gemergt worden, während ein Korrektur-Commit noch entstand:

```
remote: - Cannot force-push to this branch
```

Ein *normaler* Push auf denselben Branch lief unmittelbar davor und danach
durch; verboten war das Umschreiben, nicht das Schreiben. Die Regel dahinter war
`non_fast_forward` im inzwischen entfernten Ruleset `~ALL`. Auf `main` greift
dieselbe Regel weiterhin, aus dem Ruleset `main`. Zwei Handgriffe:

- **Basis nachziehen heisst weiterhin `git merge origin/main`, auch auf dem
  eigenen Branch.** Nicht mehr, weil die Plattform den Rebase verweigert,
  sondern weil ein Force-Push die Review-Threads und Check-Runs eines offenen PR
  von ihren Commits trennt — und weil auf demselben Ref womöglich eine zweite
  Session schreibt (siehe «Wenn zwei Agenten dasselbe tun»). Dass der Push heute
  durchginge, ist kein Grund.
- **Wer die Sperre auf `main` für ein Netzproblem hält, verliert den Commit.**
  Die Meldung nennt eine Regelverletzung (`GH013`), keinen Übertragungsfehler;
  ein Wiederholungsversuch mit Backoff scheitert beliebig oft gleich.

Der Pfadfilter ist die Falle: Auf einem reinen Doku-PR fehlt dieser Check in
der Liste, und das ist der Normalfall, nicht das Symptom aus Teil 1. Erst
wenn *gar kein* Check läuft, gilt dort der Merge-Konflikt-Verdacht. Beide
brauchen Docker bzw. gitleaks und sind damit die zwei Gates, die sich nicht
so nebenbei lokal nachfahren lassen.

Vor dem Merge-Konflikt-Verdacht steht aber noch eine billigere Erklärung: Alle
drei PR-Gates filtern auf `branches: [main]` (`ci.yml`, `security.yml`,
`image-size.yml`). Ein PR gegen eine andere Basis läuft völlig ungeprüft — er
ist nicht grün, weil nichts zu beanstanden war, sondern weil nichts gefragt
wurde. Also erst die Basis prüfen, dann den Merge-Konflikt vermuten.

`draft-release.yml` ist kein Gate — nur `workflow_dispatch`. Wie ein Release
abläuft, steht unten unter «Release».

**Ein Workflow, der nicht parst, wird nicht rot — er faellt aus.** GitHub
startet ihn gar nicht, es entsteht kein Check-Run, und in der Liste des PR
fehlt er einfach; nach Teil 1 sucht man dann zuerst den Merge-Konflikt. Am
18.9.2026 ist genau das um Haaresbreite passiert: `name: codex-gate: Status
setzen` ist ungueltiges YAML (unquotierter Skalar mit «: »), und geprueft hat
es im Repo nichts — `test_dependencies.py` liest die Workflows als *Text*.
Seither hält `tests/test_workflows.py` beide Halften fest: dass jede Datei
parst, und dass sie `on:` und `jobs` trägt. Das zweite ist nicht Zierde — eine
geleerte Datei parst (`yaml.safe_load("")` ist `None`) und käme sonst durch.

Dafür steht `pyyaml` im `[dev]`-Extra, als Spanne und nicht exakt gepinnt: Es
entscheidet, ob gültiges YAML parst, und daran ändert ein Minor-Update nichts.

**Den `on:`-Block nicht über `safe_load` suchen — in keiner der beiden
Richtungen.** PyYAML ist YAML **1.1**, dort wird das blanke `on:` zum Boolean
`True`; die Schlüssel von `ci.yml` sind `['name', True, 'jobs']`. Wer auf
`"on"` prüft, baut sich also einen Fehlalarm auf jeden Workflow. Die
naheliegende Gegenrichtung ist aber die gefährliche: `on:`, `true:` und `yes:`
landen alle auf demselben Schlüssel `True`, `1:` landet auf `1`, und
`1 == True` ist in Python wahr. Ein Workflow mit `true:` statt `on:` hat für
GitHub **gar keinen Auslöser** und läuft nie — eine Prüfung auf `True` bliebe
grün, also blind für genau das lautlose Verschwinden, um das es hier geht.
Aufgedeckt von einem Codex-Review auf PR #118 (P2), nachdem die
Fehlalarm-Richtung schon dokumentiert war.

Gelesen wird deshalb die **geschriebene Form** statt des aufgelösten Werts:
`yaml.compose` hält beim Knotenbaum an, wo ein Schlüssel-Skalar seinen Text
noch trägt (`'on'`, `'true'`, `'1'`). `oberste_schluessel()` in
`tests/test_workflows.py` macht genau das.

Die Matrix setzt kein `fail-fast: false`: Eine rote 3.11 bricht 3.12 und 3.13
ab, bevor sie etwas sagen.

Es gibt kein Coverage-Gate. Kein `include` unter `[tool.ruff]` setzen — der
Umfang sind die drei Pfade im Gate-Befehl selbst. Wer ihn prüfen will, zählt
nach statt hier abzulesen: `ruff check src/ tests/ scripts/ --show-files | wc -l`.
`ruff format` meldet dabei eine Datei mehr als `ruff check`, weil 0.16 auch
Markdown formatiert und damit `tests/fixtures/PROVENANCE.md` mitnimmt — zwei
Zahlen, kein Fehler.

**Fixtures: vorhanden, 20 Stück plus `tests/fixtures/PROVENANCE.md`** mit
Aufnahmedatum und dem Grund für den Schnitt — eine Antwort je *Abfrage*, nicht
je Endpunkt, weil fast alles über denselben SPARQL-Endpunkt läuft. Neu
aufzeichnen mit `PYTHONPATH=src python scripts/record_fixtures.py`.

**Live-Tests:** `.github/workflows/live-tests.yml`, nächtlich per Cron
(`0 4 * * *`) plus `workflow_dispatch`. Sie sind hier also nicht bloss per
`-m "not live"` ausgeschlossen. Der Lauf wird nicht am Exit-Code gemessen,
sondern von `scripts/classify_live_run.py` in `clear` / `finding` / `unknown`
eingeordnet — ein Lauf, in dem alles übersprungen wurde, gilt nicht als
Erfolg, und nur ein `finding` öffnet ein Issue. `unknown` schliesst keines.
`unknown` ist auch ein Lauf, dessen Fehlschläge **alle** Lücken der Quelle
sind: Die Quelle hat geantwortet, nur ohne den Anker-Datensatz (LINDAS ohne
Station 2099, 17.08./21.08./17.10.2026) oder mit einem Teilgraphen (34 statt
über 200 Stationen, 17.08.2026). Wo ein Tool dazwischensteht, entscheidet die
rohe Abfrage, ob die Lücke bei der Quelle liegt — sonst verdeckte die
Markierung ein Tool, das selbst kürzt. Solche Zusicherungen tragen
`check(..., quellenluecke=True)`, der Hook in `tests/conftest.py` markiert den
Testfall im JUnit-XML. Ein einziger unmarkierter Fehlschlag macht den Lauf
wieder zum `finding`. Der Job bleibt bei `unknown` rot, nur ohne Issue — rot
über mehrere Nächte heisst also auch hier untersuchen, denn ein dauerhaft
fehlender Anker (umbenanntes Prädikat) sieht genauso aus.
Gleich eingeordnet wird genau ein weiterer Fall, und nur für `opendata.swiss`:
eine gestörte CKAN-API. Die Quelle verpackt jeden API-Fehler in eine
HTML-Seite mit **HTTP 200**; der Status steht nur im Seitentitel (gemessen am
14.11.2026, aufgezeichnet unter `tests/recorded_errors/`). `_get_ckan` liest
ihn aus. Ein versteckter 5xx und eine Seite ohne Status sind nach der
Wiederholungsstaffel `unknown`; ein versteckter 4xx bleibt ein `finding` —
fehlt der Anker-Datensatz, hat die Quelle geantwortet. Für jede andere Quelle
bleiben «2xx ohne JSON» und ein 5xx ein `finding`. Die Läufe vom 23.8. und
11.11.2026 («HTTP 200, kein JSON») waren dieser Fall; drei Monate lang galt er
als Formverletzung, weil nur die ersten 120 Zeichen der Antwort geloggt
wurden und der Titel bei Zeichen 327 steht.
`schedule` greift nur auf dem Default-Branch: Eine Änderung an Kadenz oder
Workflow ist auf einem Branch wirkungslos und wird erst nach dem Merge scharf.
Vorher von Hand per `workflow_dispatch` prüfen.

### Release

**Ablauf, in dieser Reihenfolge:**

1. **Version an allen Stellen anheben:** `pyproject.toml`, `server.json`
   (`version` und `packages[0].version`), die Versions-Badges in `README.md` und
   `README.de.md`. `python scripts/check_version_sync.py` prüft genau diese.
   `__version__` kommt aus den Paket-Metadaten und meldet lokal erst nach
   `pip install -e ".[dev]"` die neue Nummer.
2. **CHANGELOG:** Aus `[Unreleased]` wird `## [X.Y.Z] – JJJJ-MM-TT`, darüber
   ein leeres `## [Unreleased]`. `draft-release.yml` übernimmt den Abschnitt
   **wörtlich** als Release-Text — alles zwischen `## [X.Y.Z]` und der nächsten
   `## [`-Zeile. Oben gehört deshalb eine Zusammenfassung hin, die allein steht;
   der Abschnitt für v0.7.1 war 326 Zeilen lang. Den Extraktionsschritt kann
   man lokal mit demselben `awk` aus dem Workflow nachfahren.
3. **Patch oder Minor wird gemessen, nicht erinnert:** `tool-snapshot.json` des
   letzten Tags gegen `HEAD` vergleichen — welche Tools neu, entfernt, geändert.
   Für v0.7.1 ergab das am 22.11.2026: 21 Tools, keins neu oder weg, geändert
   nur `env_hazard_overview` und `env_hazard_regions`. Für v0.7.2 am
   26.11.2026: Snapshot identisch (derselbe Hash), `src/` unverändert. Die
   Versionsnummer steht nicht im Snapshot — `tool_snapshot.py check` blieb nach
   dem Bump grün, ein reiner Release-Bump braucht also keinen neuen Snapshot.
4. **Nach dem Merge:** Actions → «Draft Release» starten (Version leer = aus
   `pyproject.toml`). Das legt nur einen **Entwurf** an, mit Tag `v<version>`.
   Veröffentlichen ist der unumkehrbare Klick eines Menschen; er startet
   `publish.yml`, dessen PyPI-Job auf die Freigabe im Environment `pypi` wartet.

**Den Release nicht von Hand im Release-UI anlegen.** Am 22.11.2026 hiess der
Tag `V0.7.1` — grosses V, angelegt ohne `draft-release.yml`, das den Tag selbst
aus `pyproject.toml` bildet. `publish.yml` rechnete damals
`${GITHUB_REF_NAME#v}` und strich nur ein kleines `v`. PyPI bekam korrekt
`0.7.1` (der Build liest `pyproject.toml`), die MCP Registry einen Eintrag
`V0.7.1`. Weil das kein Semver ist, wurde er nie «latest»; Clients sahen weiter
die Vorversion. Seit #150 prüft `scripts/release_version.py` im Build-Job: ein
`v` oder `V` wird entfernt, der Rest muss exakt `pyproject.toml` entsprechen und
`X.Y.Z` sein — ein falscher Tag bricht ab, bevor PyPI etwas bekommt.

**Der erste Release über den gehärteten Weg, gemessen: v0.7.2 am 26.11.2026.**
Auch er entstand **nicht** über `draft-release.yml`, sondern im Release-UI —
wie v0.7.1; der letzte Lauf von `draft-release.yml` ist vom 20.09.2026 (v0.7.0).
Der Tag war diesmal richtig (`v0.7.2`), deshalb ging alles durch:

| Zeit (UTC) | Schritt |
|---|---|
| 03:40:59 | #154 gemergt (`12c020f`) |
| 03:43:41 | Release `v0.7.2` veröffentlicht |
| 03:43:45–03:43:56 | Build, darin die Tag-Prüfung |
| 03:44:05–03:44:24 | PyPI |
| 03:44:26–03:44:31 | MCP Registry; `registry-status` übersprungen |

Danach PyPI 0.7.2 mit Wheel und sdist, Registry 0.7.2 `active` und «latest»,
`V0.7.1` weiter `deleted`. In `meteoswiss-mcp` lief v0.7.1 am selben Tag gleich
(dort hat `draft-release.yml` noch nie gelaufen).

Was daraus folgt:

- **Belegt ist live nur der gute Pfad.** Dass die Tag-Prüfung einen falschen
  Tag abfängt, zeigen die Tests, kein echter Lauf. Sie ist der Grund, warum der
  Weg übers UI keinen kaputten Registry-Eintrag mehr erzeugen kann — aber ein
  Release mit Tippfehler endet jetzt in einem roten Build mit veröffentlichtem
  Tag, statt in einem Entwurf, den man vor dem Klick korrigiert.
- **Der UI-Weg verliert den Release-Text, den der Workflow baut.** Der Text von
  v0.7.2 begann mit der Überschrift `## [0.7.2] – 2026-11-26`, die neben dem
  Titel doppelt stand, und ihm fehlte die Fusszeile mit dem Verweis aufs
  CHANGELOG (am 15.12.2026 nachgezogen, siehe unten). Das Ziel heisst `main`
  statt eines Commits: Der Tag entsteht auf
  dem, was im Moment des Klicks auf `main` liegt, nicht auf dem geprüften
  Merge-Commit. Am 26.11. war das noch derselbe (`12c020f`); garantiert ist es
  nicht.
- **Ob ein Release aus dem Workflow stammt, ist abzulesen, nicht zu erinnern.**
  v0.7.0 (20.09.2026) ist die Positivkontrolle: ein Lauf in der Liste von
  `draft-release.yml`, Autor `github-actions[bot]`, ein SHA als Ziel, ein Text
  ohne Überschrift und mit Fusszeile. v0.7.1 und v0.7.2 zeigen das Gegenteil:
  Autor `malkreide`, Ziel `main`. Die Überschrift vorn war bis zum 15.12.2026
  das dritte Merkmal; seit der Korrektur des Texts trägt nur noch die
  Lauf-Liste, der Autor und das Ziel. `created_at` eines Release taugt dafür
  nicht: GitHub gibt dort das Datum des Commits an, nicht das der Anlage.

```bash
curl -sS "https://api.github.com/repos/<owner>/<repo>/actions/workflows/draft-release.yml/runs?per_page=3" \
  | jq -r '.total_count, (.workflow_runs[] | .created_at)'
curl -sS "https://api.github.com/repos/<owner>/<repo>/releases/tags/v<version>" \
  | jq -r '.author.login, .target_commitish, (.body | split("\n")[0])'
```

Bei der Kontrolle nach v0.7.2 wurden nur die Ziele abgefragt — PyPI, Registry,
Tag —, nicht der Weg; dass der Workflow gar nicht lief, fiel erst beim
Nachtragen der Erfahrung in `meteoswiss-mcp` auf. Die zwei Abfragen oben
gehören deshalb mit zur Nachkontrolle.

**Ein Release-Text lässt sich nachträglich korrigieren, aber nicht vom
Agenten.** Am 15.12.2026 bekamen v0.7.2 hier und v0.7.1 in `meteoswiss-mcp` den
Text, den `draft-release.yml` gebaut hätte. Der Ablauf:

1. **Den Text bauen wie der Workflow.** Den Abschnitt mit demselben `awk` aus
   dem CHANGELOG auf `main` ziehen, dann eine Leerzeile, `---`, eine Leerzeile
   und die Zeile «Vollständiges Änderungsprotokoll: [CHANGELOG.md](CHANGELOG.md)»
   anhängen, genau wie der Schritt in `draft-release.yml`.
2. **Gegen den Live-Text vergleichen, bevor man ihn ersetzt.** Bei v0.7.2 war
   der Abschnitt Zeile für Zeile gleich dem Live-Text ohne dessen Überschrift:
   Geändert hat sich also nur die Form. Bei `meteoswiss-mcp` v0.7.1 war es
   anders: Der Live-Text behauptete «über das neue `draft-release.yml`», und
   die Korrektur stand vorher schon im CHANGELOG. Nur der Vergleich zeigt,
   welcher der beiden Fälle vorliegt.
3. **Ersetzen muss ein Mensch.** Ein `PATCH` auf den Release aus der Session
   kam am 14.12.2026 mit HTTP 403 zurück:

   ```
   Creating, editing, or deleting releases is not permitted for this session type.
   ```

   Der Verweis in der Antwort zeigt auf `docs.anthropic.com`; die Absage kommt
   also vom Proxy, nicht von GitHub (die Kopfzeile `x-github-request-id` wurde
   dabei nicht geprüft). Sie ist eine vierte Absage neben den drei aus Teil 1,
   und wie dort gilt: nicht umgehen. Gewirkt hat beim Menschen
   `gh release edit v<version> -R <owner>/<repo> --notes-file <datei>`, mit
   einer Datei, die auf **seinem** Rechner liegt; ein Pfad im Scratchpad der
   Session existiert dort nicht.
4. **Die API ist die Quittung, nicht die Rückmeldung.** Bei `meteoswiss-mcp`
   hiess es zweimal «Text eingefügt» (im Web-Editor), und die API meldete
   beide Male den alten Text mit unverändertem `updated_at`. Warum, ist nicht
   geklärt. Erst `gh release edit` kam an. Geprüft wird mit
   `-H "Cache-Control: no-cache"`, an `updated_at` (nicht `created_at`), am
   neuen Satz und an der Fusszeile.

Gemessen danach: v0.7.2 `updated_at` 2026-12-15, 04:30:52 UTC, der Text gleich
der gebauten Datei bis auf eine Leerzeile am Ende, die `gh` anhängt. Der Tag
blieb auf `12c020f`. **Das Bearbeiten löst keinen Release aus:** `publish.yml`
hört nur auf `release: types: [published]`, und der letzte Lauf blieb der vom
26.11.2026. Autor und Ziel ändern sich durch das Bearbeiten nicht; die Herkunft
aus dem UI bleibt damit ablesbar.

**Die älteren Releases, am 15.12.2026 durchgesehen.** Alle 12 Releases hier und
die 10 von `meteoswiss-mcp` wurden gegen den `awk`-Auszug aus dem CHANGELOG auf
`main`, gegen die Tags, gegen `pyproject.toml` am Tag und gegen die Uploads auf
PyPI geprüft. Für dieses Repo:

| Befund | Releases |
|---|---|
| stimmt | v0.7.2, v0.7.0 |
| nur Form: Überschrift vorn, keine Fusszeile, sonst Zeile für Zeile der CHANGELOG-Abschnitt | `V0.7.1`, v0.6.0, v0.5.3, v0.5.2, v0.5.1, v0.5.0, v0.4.1 |
| Inhalt falsch | v0.2.0: «Erster getaggter Release», obwohl v0.1.0 am 29.03.2026 getaggt, veröffentlicht und auf PyPI war |
| eigener Kurztext, kein Fehler belegt | v0.4.0, v0.1.0 |

Die acht Korrekturen hier liefen am 17.12.2026 zwischen 05:18:22 und 05:18:30
UTC, zusammen mit neun in `meteoswiss-mcp`: ein Skript des Menschen, das je
Datei `gh release edit` aufruft. Gemessen danach wie oben: alle 17 Texte gleich
den Dateien, Tags, Status, Autor und Ziel unverändert, kein neuer Lauf von
`publish.yml`. Die Formfälle tragen jetzt den Workflow-Text, v0.2.0 seinen
handgeschriebenen Text mit korrigiertem ersten Satz und datiertem Vermerk. Der
Vermerk nennt den 15.12.2026, den Tag, an dem er geschrieben wurde; auf GitHub
steht er seit dem 17.12.
Handgeschriebene Texte aus der Zeit vor dem Workflow wurden nur so weit
geändert, wie ein Fehler belegt war, und nicht durch den CHANGELOG-Abschnitt
ersetzt.

Was dabei aufgefallen ist:

- **Texte aus dem Release-UI tragen CRLF-Zeilenenden**, der `awk`-Auszug nicht.
  Vor dem Vergleich `tr -d '\r'`, sonst weicht jede Zeile ab.
- **Eine Abweichung um genau die Fusszeile ist ein Fehler des Vergleichs.** Der
  erste Durchlauf meldete bei v0.7.2 und v0.7.0 je vier abweichende Zeilen: Das
  Abschneiden der Fusszeile scheiterte an einer Leerzeile dahinter. Beide
  Releases waren richtig.
- **Ein Lauf in der Liste von `draft-release.yml` ist kein Beleg für einen
  Release aus dem Workflow.** Am 28.07.2026 lief er dreimal mit Erfolg, am
  03.08. einmal mit Fehler. Die Releases v0.5.0 und v0.6.0 vom selben Tag
  stammen trotzdem von `malkreide` mit Ziel `main`, und einen Entwurf gibt es
  heute keinen. Was die Läufe angelegt haben, ist nicht mehr zu klären: Ihre
  Logs liefern HTTP 410. Die Lauf-Liste zählt also nur zusammen mit Autor und
  Ziel.
- **Tag-Name und Paketversion sind zwei Dinge.** In `meteoswiss-mcp` liegt
  `v0.2.0` auf einem Commit mit `version = "0.1.0"` und hat das Paket 0.1.0 auf
  PyPI gebracht, `v0.2.1` das Paket 0.2.0; ein Paket 0.2.1 gibt es nicht.
  Dieselbe Klasse wie `V0.7.1`. Belegt ist es nur über `pyproject.toml` am Tag
  und den Lauf «Publish to PyPI», den der Release auslöste. Seit #150 verhindert
  `scripts/release_version.py` das hier.
- **Zu vier Tags gab es keinen Release:** hier `v0.2.2` und `v0.2.3`, in
  `meteoswiss-mcp` `v0.3.2` und `v0.3.3`. Auf PyPI liegen trotzdem 0.2.3 und
  0.3.3. Für `v0.2.3` und `v0.3.3` sind die Releases am 18.12.2026
  nachgereicht (siehe unten). `v0.2.2` und `v0.3.2` haben weiterhin keinen,
  denn zu ihnen gibt es kein Paket. Die Tag-Liste und die Release-Liste sind
  zwei Abfragen:

  ```bash
  curl -sS "https://api.github.com/repos/<owner>/<repo>/tags?per_page=100" | jq -r '.[].name'
  curl -sS "https://api.github.com/repos/<owner>/<repo>/releases?per_page=100" | jq -r '.[].tag_name'
  ```

- **Die Meldung «durch» ist keine Quittung, wie oben unter 4.** Eine Kontrolle
  am 16.12.2026 um 08:24 UTC fand alle 17 Texte unverändert, mit frischer
  Antwort (die Positivkontrolle v0.7.2 zeigte ihre Änderung vom 15.12.). Die
  `updated_at` der korrigierten Releases stammen alle vom 17.12., 05:18 UTC.

**Einen Release nachreichen heisst veröffentlichen, und das startet
`publish.yml`.** Am 18.12.2026 bekamen `v0.2.3` hier und `v0.3.3` in
`meteoswiss-mcp` ihren Release. Angelegt hat ihn der Mensch: Die Session
bekommt für das Anlegen dieselbe 403-Absage wie für das Bearbeiten (oben
unter 3). Die zwei Schalter dabei:

```bash
gh release create v<version> -R <owner>/<repo> --verify-tag --latest=false \
  --title v<version> --notes-file <datei>
```

- **`--verify-tag`** bricht ab, wenn der Tag fehlt. Ohne den Schalter legt
  `gh` einen neuen Tag auf dem Default-Branch an.
- **`--latest=false`**, sonst wird der alte Release zu «Latest». Danach
  gemessen: `releases/latest` blieb hier v0.7.2 und in `meteoswiss-mcp`
  v0.7.1.

Der Release löst `publish.yml` aus, und zwar **in der Fassung am Tag**. An
beiden Tags hat der Workflow keine Tag-Prüfung und keinen Registry-Job, nur
Build und PyPI. Der Upload kann nur scheitern, denn die Dateien liegen schon
auf PyPI, und `skip-existing` ist nicht gesetzt.

**Den Workflow kurz zu deaktivieren hat den Lauf nicht verhindert.** Das
Skript rief je Repo `gh workflow disable publish.yml` auf, legte den Release an
und rief gleich danach `gh workflow enable publish.yml` auf. Alle drei Schritte
meldeten Erfolg. Trotzdem:

| Repo | Release veröffentlicht (UTC) | Lauf angelegt (UTC) |
|---|---|---|
| `swiss-environment-mcp` | 07:53:36 | 07:53:38 |
| `meteoswiss-mcp` | 07:53:38 | 07:53:40 |

Wann genau das Deaktivieren und das Einschalten wirkten, ist nicht gemessen.
Naheliegend ist, dass GitHub den Event erst nach dem Wiedereinschalten
auswertete; belegt ist das nicht. Ob ein länger deaktivierter Workflow den Lauf
verhindert, ist nicht ausprobiert.

**Geschützt hat die Freigabe im Environment `pypi`.** Beide Läufe bauten grün
und blieben am PyPI-Job stehen (`waiting`). Danach:

- Hier wurde der Job um 08:34 UTC mit dem Konto `malkreide` freigegeben und
  scheiterte mit `400 File already exists`. Er bleibt rot in der Lauf-Liste;
  auf PyPI blieben die zwei Dateien vom 07.06.2026.
- In `meteoswiss-mcp` brach der Agent den Lauf ab, mit
  `POST repos/<owner>/<repo>/actions/runs/<id>/cancel`. Die Antwort war
  `202 Accepted`, mit `x-github-request-id`; Lauf und Job stehen auf
  `cancelled`. Für den schon abgeschlossenen Lauf hier antwortete dieselbe
  Abfrage mit `409 Cannot cancel a workflow run that is completed`.

Nach einem Nachtrag also die Lauf-Liste von `publish.yml` ansehen und einen
wartenden Lauf **abbrechen, nicht freigeben**. Ein freigegebener Lauf ändert
nichts, hinterlässt aber einen roten Lauf, den nur Löschen entfernt.

**Ein grüner Publish-Lauf ist kein Beleg.** Am 22.11.2026 waren alle drei Jobs
grün, und die Registry führte trotzdem die Vorversion. Nach jedem Release beide
Ziele selbst abfragen:

```bash
curl -sS https://pypi.org/pypi/swiss-environment-mcp/json | jq -r .info.version
curl -sS "https://registry.modelcontextprotocol.io/v0/servers?search=io.github.malkreide/swiss-environment-mcp&version=latest" \
  | jq -r '.servers[].server.version'
```

**Reparieren ohne neuen Release** — Handstart von `publish.yml`, nur auf
`main`; Build und PyPI werden dabei immer übersprungen:

- `action: publish` (Standard): nur der Registry-Job, Version aus
  `pyproject.toml`, die auf PyPI liegen muss. Ein zweiter Release würde nicht
  helfen: PyPI lehnt eine vorhandene Version ab (kein `skip-existing`), und der
  Registry-Job hängt am PyPI-Job.
- `action: set-status` mit `version`, `status`, `message`: setzt den Status
  **genau einer** Version (`deleted`/`deprecated`/`active`). Löschen geht in
  der Registry nicht («Server metadata is never permanently removed»);
  `deleted` blendet aus den Standardlisten aus, bleibt mit
  `include_deleted=true` abrufbar und ist mit `active` umkehrbar. Die aktuelle
  Version aus `pyproject.toml` lässt sich nicht verstecken.

Beides lief: am 22.11.2026 das Nachreichen von `0.7.1` (danach «latest»), am
24.11.2026 `V0.7.1` → `deleted` (Standardliste ohne den Eintrag, Einzelabfrage
HTTP 404, mit `include_deleted=true` Status `deleted`).

**Beim Handstart ist die Lauf-Liste die Quittung.** Zweimal, am 22. und am
24.11.2026, hiess es «gestartet», und es war **kein** Lauf entstanden — weder
grün noch rot, gar keiner. Ein Lauf, der an einer Sperre scheitert, steht rot in
der Liste; fehlt er, ist der Start nicht bei GitHub angekommen. Das ist in einer
Abfrage zu sehen:

```bash
curl -sS "https://api.github.com/repos/<owner>/<repo>/actions/workflows/publish.yml/runs?event=workflow_dispatch&per_page=3"
```

Der Agent kann den Handstart selbst auslösen — GitHub-MCP `actions_run_trigger`,
Methode `run_workflow`, am 24.11.2026 mit HTTP 204 angenommen. Weil das PyPI
oder die Registry verändert, nur auf ausdrückliche Bitte. Wie `schedule` steht
auch `workflow_dispatch` erst zur Verfügung, wenn der Workflow mit diesem
Auslöser auf dem Default-Branch liegt — ein Handstart lässt sich also nicht vor
dem Merge ausprobieren.

**`mcp-publisher` lokal auszuführen ist kein Weg.** Herunterladen und Starten
des Binary hat das Berechtigungssystem dieser Umgebung am 22.11.2026 abgelehnt,
und ohne Login des Maintainers könnte es ohnehin nichts ändern. Die
Registry-Aktionen laufen über `publish.yml` mit GitHub-OIDC. Die Befehle stehen
in der [CLI-Referenz](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/cli/commands.md).
