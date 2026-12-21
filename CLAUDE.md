# RadioLearn — Operational guidance for Claude sessions

This repo is driven by a daily Claude session that executes the RadioLearn
routine described in the chat prompt (the **spec**). To prevent the routine
from being left half-executed (no outbox = no Telegram delivery), follow
these rules **strictly**.

## Calendario — 3 pillole a settimana (CRITICAL, OVERRIDE dal 2026-11-21)

**Decisione dell'utente (2026-11-21):** una pillola al giorno era troppo; i
tassi di risposta lo mostrano. Da ora le teaching pill escono **solo lunedì,
mercoledì e venerdì**, per lasciare più tempo per studiare e rispondere.
Questa sezione prevale sulla «Schedule» della chat spec (Lun–Ven 8:40,
Sab–Dom 10:00).

1. **Guardia d'ingresso — prima di qualsiasi altra cosa.** Se oggi
   (Europe/Berlin) **non** è lunedì, mercoledì o venerdì
   (`today.weekday() not in (0, 2, 4)`), la routine **non fa nulla**: niente
   download del Form, niente FASE 2/2-bis/3, niente pillola, niente outbox,
   niente PR. Si chiude con una riga «giorno senza pillola (calendario
   lun/mer/ven)». Non è un'esecuzione a metà: l'atomic-execution rule non si
   applica, e non serve un sentinel. Le risposte del Form date nei giorni
   liberi vengono raccolte alla pillola successiva (le righe del Sheet non
   scadono).
2. **FASE 3 — `grace_days=5`** (non più 3):
   `cards_unanswered_after_presentation(state, grace_days=5)`. Con 3, le
   carte di lunedì sarebbero già resettate venerdì mattina. Con 5, ogni
   pillola ha circa una settimana per ricevere risposta: le carte di lunedì
   si resettano il lunedì dopo, quelle di mercoledì il lunedì dopo, quelle di
   venerdì il mercoledì dopo.
3. **Ripasso (FASE 6a)**: la regola resta `days_since_last_review >= 3`,
   `k=6`. Col calendario lun/mer/ven questo dà il ripasso il **lunedì** e il
   **venerdì** (mercoledì è a 2 giorni da lunedì). Pillole del lunedì e del
   venerdì: 6 ripassi + 3–4 nuove. Mercoledì: **pillola di recupero** (vedi
   la sezione dedicata sotto, dal 2026-12-21), oppure 3–4 nuove se il pool è
   vuoto.
   Carico settimanale: circa 22–24 domande, contro le circa 40–46 di prima.
4. **Riepilogo settimanale (FASE 5, lunedì)**: la coorte usa
   `cutoff = today - 7 giorni` (non più `- 6`), così comprende le 3 pillole
   della settimana precedente (lun, mer, ven). La pillola del lunedì
   precedente non era stata contata la settimana prima, perché nasce dopo
   FASE 5, quindi non c'è doppio conteggio. «Pillole inviate» atteso: 3.
5. **Rotazione topic**: le soglie in 7 giorni restano (≥ 1 Livello 2,
   ≥ 1 Livello 3, torace ≤ 3). Con 3 pillole a settimana questo significa in
   pratica **una pillola per livello**: un Livello 1 (torace o cardio), una
   RM addome e una RM di altri distretti.
6. **Paper (FASE 0)**: un PDF messo in Drive esce alla **prossima pillola in
   calendario**, non per forza il giorno dopo.
7. **Lo schedule del trigger**: l'interfaccia delle routine non permette di
   scegliere lun/mer/ven, quindi il trigger gira **lun–ven alle 8:40**
   (Europe/Berlin; il turno del weekend è stato tolto). Le esecuzioni di
   **martedì e giovedì sono previste** e si chiudono con la guardia del
   punto 1: non sono un guasto, e non vanno «recuperate» con una pillola.

## Pillola di recupero del mercoledì (CRITICAL, OVERRIDE dal 2026-12-21)

**Decisione dell'utente (2026-12-21):** fatica a stare dietro al ritmo, e
chiede di riproporre periodicamente le **pillole vecchie a cui non ha mai
risposto** (non l'ultima). Dati di quel giorno: le pillole sono risposte
«tutto o niente» (4/4 oppure 0/4); dal 23/11 risposte 4 pillole su 13; nel
mazzo 111 pillole con almeno 21 giorni e nessuna risposta. Il carico
settimanale non deve aumentare, quindi la pillola di recupero **sostituisce**
la pillola nuova del mercoledì, che era già quella senza ripassi.

1. **Quando.** Ogni **mercoledì**, se
   `replay = select_replay_pill(state, ledger, prefer_levels, as_of=today_iso)`
   non è `None`. Pool vuoto → mercoledì normale con topic nuovo.
2. **Quale pillola.** `unanswered_pills` considera le pillole con almeno
   **21 giorni**, con almeno una carta non archiviata, **nessuna** risposta
   `source="user"` su nessuna carta e mai riproposte. L'ordine è FIFO, dalla
   più vecchia. `prefer_levels` è l'insieme dei livelli (1/2/3) **assenti**
   da `domain_counts(ledger, days=7)` (cioè dalla pillola del lunedì): così la
   rotazione settimanale resta una pillola per livello. Se nessuna pillola del
   pool ha quel livello, si prende comunque la più vecchia.
3. **Cosa si invia.** Leggi `pills_log/<data originale>.md` e rimanda la
   pillola **com'era**: concetto, connessioni, novità originale (se c'era),
   immagini e **tutte le sue domande con i `card_id` originali** (bottoni
   `quiz_keyboard(orig_pill, qidx)` e link del Form col `card_id` originale).
   Primo messaggio: «♻️ *Pillola di recupero* — dal <data originale>,
   non ancora risposta». Non serve una nuova ricerca di novità: la regola
   «novità obbligatoria» vale per le pillole nuove. Se il log originale è
   troppo lungo puoi accorciare il concetto, ma non togliere domande.
   - I formati dei log vecchi variano (prima di fine settembre le domande non
     hanno la riga `card_id:`; l'ordine delle domande nel log è `qidx` 0, 1,
     2…). In caso di dubbio controlla quali `<pill>:<n>` esistono in
     `state["cards"]`.
   - Le domande vanno ripassate da `shuffle_quiz(items, today_pill_id)`: le
     pillole precedenti al 2026-09-28 avevano la risposta giusta quasi sempre
     in B. Se un razionale cita una lettera («B è sbagliata perché…»),
     riscrivi quella frase nominando il concetto.
   - Le carte archiviate della pillola non si rimandano.
4. **Bookkeeping.**
   - `mark_presented(state, replay_card_ids)`: le carte ripartono col periodo
     di grazia di 5 giorni; se restano senza risposta prendono un solo reset,
     come sempre.
   - `mark_replayed(state, replay, today_iso)`: ogni pillola si ripropone
     **una sola volta** (`state["replayed_pills"]`).
   - **Nessuna carta nuova** e **nessuna voce in `topics_log.json`**: il
     topic è già nel ledger alla data originale. `domain_counts` del venerdì
     non vede quindi il livello della pillola di recupero: al venerdì scegli
     il livello mancante tenendo conto anche della pillola riproposta
     mercoledì (leggila da `state["replayed_pills"]` e dal ledger).
   - Il log del giorno `pills_log/<oggi>.md` ha
     `**Topic:** ♻️ Recupero della pillola <orig>: <topic originale>` e
     `<!-- meta: replay=<orig>; tag=<tag originale>; source=replay -->`, e
     riporta le domande nell'ordine dopo lo shuffle. Il ledger non lo legge
     (nessun nuovo tag).
   - Rapporto FASE 10: «Recupero: pillola <orig> (<tag>, L<n>) — pool
     rimanente <N>».
   - Messaggio di commit/PR: `RadioLearn pill <oggi>: replay <orig>`.
5. **Riepilogo del lunedì.** Le carte riproposte hanno il prefisso della data
   originale, quindi **non** entrano nella coorte FASE 5. Nel riepilogo
   scrivi «🎯 Pillole inviate: 2 + 1 recupero» e aggiungi la riga
   «♻️ Recupero: <risposte>/<carte> della pillola <orig>».
6. **Quando il pool si svuota** (o l'utente torna a rispondere con
   regolarità) il mercoledì torna una pillola nuova. Per sospendere il
   recupero, l'utente lo chiede in chat.

## Novità dalla letteratura (OBBLIGATORIA, dal 2026-11-21)

Richiesta dell'utente: ogni pillola contiene una **novità** sull'argomento,
cioè una pubblicazione scientifica peer-reviewed degli **ultimi 24 mesi**
(rispetto alla data della pillola), con link all'abstract per approfondire.

- Trovala **solo con `web_search`** (PubMed o pagina dell'editore). Link
  all'abstract: `https://pubmed.ncbi.nlm.nih.gov/<PMID>/` oppure
  `https://doi.org/<DOI>`, esattamente come restituito dalla ricerca. Mai
  inventare PMID, DOI, autori o anno; mai `requests.get` per verificare.
- Preferisci studio originale, metanalisi o linee guida; una review solo se
  non c'è di meglio.
- Contenuto: citazione (primo autore et al., rivista, anno) + 3–5 frasi
  (domanda, disegno e n, risultato con i numeri, impatto sulla pratica).
- Posizione: messaggio dedicato «🆕 Novità dalla letteratura» dopo le
  connessioni e prima delle immagini; nel log, sezione
  `## Novità dalla letteratura`.
- Nessuna pubblicazione verificabile negli ultimi 24 mesi: scrivi «nessuna
  pubblicazione recente verificata» e mettilo tra i warning del rapporto.
  Non presentare un lavoro più vecchio come novità.
- Giorni da paper: il paper vale come novità se ha meno di 24 mesi;
  altrimenti aggiungine una recente.
- Non riproporre come novità una pubblicazione già citata in un
  `pills_log/` precedente (cerca il DOI/PMID nei log).
- Facoltativo: una delle domande nuove del quiz sulla novità.

## Write path on Claude Code on the web (CRITICAL — since 2026-06-30)

**Direct GitHub Contents-API writes no longer work from the web session.**
Anthropic's Claude Code on the web egress proxy now blocks every `PUT`/`DELETE`
to `api.github.com`:

```
403 {"message":"Write access to this GitHub API path is not permitted through this proxy."}
```

This is environment-level and **token-independent** (reads still return `200`;
a new PAT does not help). It breaks the old "routine writes to `main` via the
Contents API" model. Two channels are **not** blocked and are now the write
path:

- **git push to the *working branch*** (the proxy allows pushes to the current
  branch only, not `main`), and
- **GitHub-MCP pull-request operations** (`create_pull_request`,
  `merge_pull_request`) — routed through Anthropic's MCP channel, not the
  egress proxy.

So the routine **reads + computes in the sandbox, then delivers via git + an
MCP-merged PR**. The sandboxed `routine.py` cannot call MCP tools — only the
session can — so persistence is split: the script *dumps* artifacts; the
session *lands* them. Concretely:

1. `routine.py` does FASE 1–8 (reads via `gh_get`/`gh_list` still work) and
   builds **every** FASE-9 output **in memory** — including the topic ledger
   (`append_topic_entry`) and, on paper days, the papers state
   (`mark_paper_local`). Do **not** call any writing helper (`gh_put`,
   `gh_delete`, `append_topic`, `mark_paper_processed`); they now raise a clear
   `RuntimeError` pointing here.
2. The script's last step is
   `build_delivery(out_dir, upserts, deletes)` (in `radiolearn_lib.py`), which
   writes the artifacts + a `manifest.txt`. `upserts` is a list of
   `(repo_path, content_str)` with **`outbox/<pill_id>.json` LAST**; `deletes`
   lists processed inbox files.
3. The session runs
   `bash .github/scripts/deliver_pr.sh <manifest> <work_branch> <msg_file>`,
   which rebuilds `<work_branch>` from a clean `origin/main`, applies the
   manifest, and force-pushes. It prints `PUSHED <sha>`.
4. The session opens and **squash-merges** the PR to `main` via GitHub MCP
   (`create_pull_request` → `merge_pull_request`, `merge_method="squash"`).
   The merge lands all FASE-9 files atomically; the outbox file appearing on
   `main` triggers `send-to-telegram`.
5. Verify the drain (see the atomic-execution rule).

**FASE-9 tail of `routine.py`** (build everything in memory, then dump — no
GitHub writes):

```python
ledger = append_topic_entry(ledger, today_iso, tag, domain, level, "auto")
upserts = [
    ("sm2_state.json",            json.dumps(state,  indent=2)),
    (f"pills_log/{today_iso}.md", pill_md),
    ("topics_log.json",           json.dumps(ledger, indent=2)),
]
if is_monday:
    upserts.append(("backups/sm2_state.backup.monday.json", json.dumps(state, indent=2)))
if paper_day:                      # pstate = mark_paper_local(pstate, file_id, pill_id, title)
    upserts.append(("papers_state.json", json.dumps(pstate, indent=2)))
upserts.append((f"outbox/{pill_id}.json", json.dumps(envelope, indent=2)))   # LAST
deletes = [f"inbox/{d}.json" for d in processed_inbox_dates]
manifest = build_delivery("/tmp/radiolearn/out", upserts, deletes)
print("MANIFEST", manifest)
```

Then, in the same turn, the session runs (work branch = the session's
designated branch):

```bash
printf 'RadioLearn pill %s: %s\n' "$pill_id" "$tag" > /tmp/radiolearn/msg.txt
bash .github/scripts/deliver_pr.sh /tmp/radiolearn/out/manifest.txt <work_branch> /tmp/radiolearn/msg.txt
```

and merges the resulting PR to `main` via GitHub MCP
(`create_pull_request` head=`<work_branch>` base=`main`, then
`merge_pull_request` `merge_method="squash"`).

Because all FASE-9 files land in **one** squash commit and the session makes
**no** further `main` writes until the Action drains the outbox, the old
"state-before-outbox / outbox-last" race is gone by construction.

> Other routines with the same "PAT + Contents API" architecture are hit by the
> same proxy change and must migrate the same way (git push to the working
> branch + MCP PR merge), or run outside Claude Code on the web.

## Atomic-execution rule (CRITICAL)

The routine has 9 phases. Phases 1–6 are bookkeeping + content composition;
phases 7–9 (envelope, log, persistence) are the deliverable. The deliverable
is what actually reaches the user via Telegram. If you stop after phase 6,
the user gets nothing.

**Therefore:**

1. **Compose the full Python script first**, in `/tmp/radiolearn/routine.py`.
   Write it with `Write` (one tool call), then optionally do a single
   `Edit` pass to fix bugs you spotted on the second read. The script ends by
   calling `build_delivery(...)` (it **dumps**; it does not write to GitHub —
   see "Write path on Claude Code on the web").
2. **Execute the script, then deliver in the same turn:** run `routine.py`
   (it prints the manifest path), then `deliver_pr.sh`, then the GitHub-MCP
   PR create + squash-merge. Do not split compose / execute / deliver across
   turns — a dumped-but-unmerged manifest means no Telegram delivery.
3. After the PR is merged, fetch `git log origin/main --oneline -3` and verify
   that an `🤖 Outbox drained` commit appeared and `outbox/<pill_id>.json` is
   gone from `main` (the Action consumed the envelope). If it did not within
   ~60 s, inspect the workflow logs.
4. If you are forced to stop mid-routine for any reason, persist what you
   have to a sentinel file (e.g. `/tmp/radiolearn/state.partial.json`) and
   warn the user explicitly. Do **not** silently return.

## Formato dell'envelope outbox (CRITICAL, dal 2026-12-21)

`send.py` legge **solo** il blocco `params` di ogni messaggio. I campi della
chiamata Telegram (`chat_id`, `text`, `parse_mode`, `reply_markup`,
`disable_web_page_preview`, …) vanno **dentro `params`**, mai allo stesso
livello di `method`:

```json
{
  "pill_id": "20261221",
  "created_at": "2026-12-21T07:43:00+00:00",
  "messages": [
    {"method": "sendMessage",
     "params": {"chat_id": "8538175163", "text": "…", "parse_mode": "MarkdownV2",
                "disable_web_page_preview": true,
                "reply_markup": {"inline_keyboard": [[…]]}}}
  ]
}
```

Helper consigliato nello script:

```python
def send(text, markup=None, preview=False):
    p = {"chat_id": CHAT, "text": text, "parse_mode": "MarkdownV2",
         "disable_web_page_preview": not preview}
    if markup:
        p["reply_markup"] = markup          # dict, non stringa JSON
    msgs.append({"method": "sendMessage", "params": p})
```

e prima di `build_delivery` un controllo:

```python
assert all(m.get("method") and m.get("params", {}).get("text") for m in msgs)
```

**Il guasto del 2026-12-21.** L'envelope era stato scritto «piatto»
(`{"method": "sendMessage", "chat_id": …, "text": …}`). `send.py` ha letto
`params = {}` e Telegram ha risposto `400 Bad Request: message text is empty`
al primo messaggio. L'Action si ferma al primo errore e tiene il file, quindi
non è partito nulla e non ci sono stati doppioni. La correzione è stata una
seconda PR con il solo `outbox/<pill_id>.json` riscritto nel formato giusto.
Se l'`🤖 Outbox drained` non arriva, il primo controllo è il log di
*Send to Telegram* (`gh api repos/<repo>/actions/jobs/<job_id>/logs`).

## Persistence order (non-negotiable)

FASE 9 set: `sm2_state.json`, `pills_log/<YYYY-MM-DD>.md`, `topics_log.json`,
**(Monday) `backups/sm2_state.backup.monday.json`**, **(paper days)
`papers_state.json`**, and `outbox/<pill_id>.json` — plus the `deletes` for
processed inbox files. Pass them to `build_delivery(out_dir, upserts, deletes)`
in that order, with **`outbox/<pill_id>.json` LAST** in `upserts`.

Under the PR-merge write path the whole set lands on `main` in **one atomic
squash commit**, so the receiver Action always sees consistent SM-2 data
alongside the outbox — the ordering in `upserts` is now cosmetic, not a
correctness requirement. Keep the outbox last anyway for readability and so the
list still reads correctly if the mechanism ever reverts to sequential writes.

The old per-write race (a write landing on `main` *after* the outbox while
`send-to-telegram` is mid-flight — what broke on 2026-06-15, the Monday backup)
**cannot happen** here: everything is in the single merge commit and the session
performs **no** further `main` write until the Action has drained the outbox.
The one rule that survives: after the merge, do not push anything else to `main`
until you have seen the `🤖 Outbox drained` commit.

(The send-to-telegram / poll-telegram Actions run server-side, are not behind
the egress proxy, and continue to use git push with `git pull --rebase`
retries — unchanged.)

## Library helpers

`.github/scripts/radiolearn_lib.py` exports these helpers in addition to the
GitHub + SM-2 API documented at the top of the file:

- `esc(text)` — MarkdownV2 escape (Telegram).
- `link(text, url)` — MarkdownV2 inline link.
- `quiz_keyboard(pill_id, qidx)` — 0–5 inline self-assessment keyboard.
- `shuffle_quiz(items, seed)` / `shuffle_options(item, seed, target=None)` —
  **obbligatorio**, vedi "Randomizzazione della risposta corretta" sotto.
- `archive_cards(state, ids)` / `unarchive_cards(state, ids)` /
  `archived_cards(state)` / `apply_form_archive_requests(state, fstate,
  csv_text)` — archiviazione delle domande non gradite, vedi "Archiviazione
  delle domande" sotto.
- `gh_put_retry(path, content, msg, sha)` — `gh_put` with one retry on
  `409`/`422` (refetch sha) and `5xx` (sleep 3 s). **Writes — proxy-blocked on
  the web; do not call it from the routine** (it raises a `RuntimeError`
  pointing at the delivery path). Kept for Actions-side tooling.
- `load_topics_ledger()` / `recent_topic_tags(ledger)` (default: **tutto lo
  storico**; vedi l'override del 2026-08-17) /
  `domain_counts(ledger, days=7)` — topic de-dup ledger (see "Topic
  de-duplication" below). To record today's topic use the **pure**
  `append_topic_entry(ledger, date_iso, tag, domain, level, source)` (no I/O)
  and dump the result as the `topics_log.json` upsert — **not** `append_topic`
  (which writes).
- `load_papers_state()` / `paper_is_processed(pstate, file_id)` and
  `PAPERS_DRIVE_FOLDER` — paper ingestion (see "Paper-derived pills" below). To
  mark a paper consumed use the **pure** `mark_paper_local(pstate, file_id,
  pill_id, title)` (no I/O) and dump `papers_state.json` — **not**
  `mark_paper_processed` (which writes).
- `build_delivery(out_dir, upserts, deletes=None)` — write the FASE-9 artifacts
  + `manifest.txt` for `.github/scripts/deliver_pr.sh`. This is the routine's
  final step (see "Write path on Claude Code on the web").
- `unanswered_pills(state, min_age_days=21, as_of=None)` /
  `select_replay_pill(state, ledger, prefer_levels, min_age_days=21, as_of=None)` /
  `mark_replayed(state, pill_id, day)` — pillola di recupero del mercoledì
  (vedi la sezione dedicata).
- `mark_presented(state, card_ids, day=None)` /
  `cards_unanswered_after_presentation(state, grace_days=3)` /
  `apply_forgotten_reset(state, card_ids)` / `card_last_presented(state, cid)`
  — presentation tracking, the basis of the corrected FASE 3 (see "FASE 3 —
  reset solo delle carte MOSTRATE").
  `cards_overdue_without_answer` è **deprecata**: non usarla in FASE 3.

Prefer these helpers over reinventing them in the daily script. Smaller
scripts are less likely to be left half-executed.

## FASE 3 — reset solo delle carte MOSTRATE (CRITICAL, OVERRIDE dal 2026-08-16)

Questa sezione **sostituisce** la regola FASE 3 della chat spec
(`cards_overdue_without_answer` → reset di ogni carta scaduta).

**Il guasto.** FASE 3 chiamava `cards_overdue_without_answer(state,
answered_today)`, che ritorna **ogni** carta scaduta — comprese le ~280 al
giorno che la routine non ha mai mostrato all'utente. Ognuna veniva resettata
con `quality=0`, che azzera `repetitions`, riporta `interval` a 1 e riarma
`next_review = domani`: due giorni dopo la carta è di nuovo scaduta e viene
resettata di nuovo, per sempre. Il ciclo non richiede alcun comportamento
dell'utente. Stato misurato il 2026-08-16, prima della correzione:

- **338/338** carte con `repetitions = 0`, **325/338** al floor `ef = 1.3`,
  **0** carte mature, `interval = 1` ovunque;
- **7382** righe `source="reset"` contro **142** risposte genuine (52:1);
- **101/101** risposte sufficienti del Form annullate da un reset entro ~48 h;
- in un mese le uniche carte mai proposte come ripasso venivano dalle 4
  pillole più vecchie (`20260514/15/17/19`): il 97 % del mazzo non è mai stato
  ripassato.

Sintomo per l'utente: «vengono proposte sempre le stesse carte anche se
assegno voti alti al Google Form». Il Form era innocente (107/107 risposte
ingerite correttamente); i voti alti venivano semplicemente cancellati.

**La regola nuova.**

1. **FASE 6 DEVE marcare come presentate tutte le carte della pillola**, subito
   dopo aver composto il quiz — sia le domande nuove sia i **ripassi** (che
   riusano il `card_id` originale, quindi la ri-presentazione è altrimenti
   invisibile):

   ```python
   mark_presented(state, [f"{pill_id}:{i}" for i in range(n_new)] + review_cids)
   ```

   Senza questa chiamata FASE 3 non può distinguere «chiesta e ignorata» da
   «mai chiesta», ed è esattamente il bug che ha appiattito il mazzo.

2. **FASE 3 usa il selettore nuovo**, mai più `cards_overdue_without_answer`:

   ```python
   forgotten = cards_unanswered_after_presentation(state, grace_days=3)
   apply_forgotten_reset(state, forgotten)     # NON update_card(...) a mano
   ```

   Il selettore ritorna solo le carte effettivamente mostrate ≥ 3 giorni fa,
   senza risposta `source="user"` da quella presentazione, **e non già
   penalizzate per la stessa presentazione**. `apply_forgotten_reset` applica il
   reset e timbra `penalised_for`: è quel timbro a limitare la punizione a **un
   solo reset per pillola non risposta** invece di uno ogni due giorni a vita.
   Verificato: carta presentata e mai risposta → 1 reset in 20 giorni (col bug
   ne prendeva 10).

   Il marcatore è un campo esplicito e **non** una riga `source="reset"` in
   `history`, così il conteggio "Carte dimenticate" di FASE 5 resta indipendente
   dal meccanismo anti-ripetizione.

`cards_overdue_without_answer` resta nella libreria solo per compatibilità ed è
marcata deprecata: **non usarla in FASE 3.**

**Selezione ripasso a due code.** `select_review_candidates` ora serve prima la
coda **attiva** (`repetitions >= 1`, carte già in ciclo) e poi riempie con il
**backlog** (`repetitions == 0`). Serve davvero: le 220 carte legacy mai
risposte hanno `next_review` alla data della pillola originale, quindi su pura
urgenza batterebbero per sempre qualsiasi carta in ciclo. Misurato su 180
giorni simulati alla cadenza attuale: ordinamento per sola urgenza → **0** carte
con un secondo ripasso e **3** mature; a due code → **79** con secondo ripasso e
**28** mature.

**Capacità — deciso dall'utente il 2026-08-17.** Il mazzo cresce di ~4
carte/giorno; con `k=3` ogni 3 giorni se ne ripassava ~1/giorno. Due leve
possibili: accorciare la cadenza o allargare il bundle. **L'utente ha scelto il
bundle**: `k=6`, cadenza invariata a 3 giorni.

**Il vincolo vero è il tasso di risposta, non `k` e non le carte nuove.**
Misurato (12 seed, 180 giorni, crescita del mazzo inclusa) con `k=6`:
compliance 1.0 → 84 mature; 0.8 → 43; 0.5 → 10; 0.3 → 0. Ridurre le carte nuove
da 4 a 1 al giorno **non cambia nulla** (6 mature in entrambi i casi): la coda
attiva ha già la precedenza su quella di backlog, quindi il backlog non le
sottrae slot. L'unica leva che sposta davvero le carte mature è rispondere a
più quiz di ripasso.

Corollario per chi scrive il rapporto FASE 10 o parla con l'utente: se il
consolidamento è basso, la causa non è la configurazione — è che i ripassi
inviati non ricevono risposta. Verificare lì prima di proporre di alzare `k`.

## Randomizzazione della risposta corretta (CRITICAL, dal 2026-09-28)

**Il guasto.** Non c'era alcuna randomizzazione: la sessione scrive a mano
domande e opzioni e tende a mettere la risposta giusta in B. Audit su 542
domande di `pills_log/`: corretta = **B 69 %**, C 17 %, A 14 %, **D 0,4 %**
(atteso ~25 % ciascuna). L'utente se n'è accorto. Effetto: si prendono voti
alti indovinando «B», e i punteggi SM-2 risultano gonfiati.

**La regola.** Dopo aver composto *tutte* le Q&A della pillola (ripassi +
nuove) e **prima** di costruire i messaggi Telegram e il log:

```python
items = shuffle_quiz(items, pill_id)   # ripassi e nuove nella stessa lista
```

- Gli item sono dict `{"q", "opt": [("A", testo), …], "ans": "B", "rat"}`.
- `shuffle_quiz` distribuisce le lettere corrette in blocchi A–D mescolati
  (a n≈10 il solo shuffle casuale darebbe lotti sbilanciati); è
  deterministico per `pill_id`, quindi rigenerare la pillola dà lo stesso
  ordine.
- Le opzioni «Tutte/Nessuna delle precedenti», «Entrambe» restano al loro
  posto; se è quella la risposta giusta non viene spostata.
- **Il razionale (`rat`) e le altre opzioni non devono citare lettere**
  («A inverte le densità…»): dopo lo shuffle sarebbero sbagliate. Nomina il
  concetto.
- Le domande già archiviate non vengono riscritte.
- Verifica veloce a fine mese: la distribuzione delle lettere corrette nei
  nuovi `pills_log/` deve stare intorno al 25 % per lettera.

## Archiviazione delle domande (dal 2026-09-28)

L'utente può togliere dal ciclo le domande che non gli interessano.
«Archiviata» = la carta resta in `sm2_state.json` con tutta la storia
(`archived: true`, `archived_on`), ma non è mai *due*, non viene scelta per il
ripasso (`cards_due` / `select_review_candidates`), non viene resettata come
dimenticata (`cards_unanswered_after_presentation`) e non entra nella coorte
FASE 5. Niente viene cancellato: si annulla con `unarchive_cards`.

**Canali di richiesta**

1. **Chat con la sessione**: «archivia 20260806:1» oppure «archivia tutta la
   pillola 20260810». La sessione chiama `archive_cards(state, ids)` (un id
   senza `:` = tutte le carte di quella pillola), poi consegna
   `sm2_state.json` con `deliver_pr.sh` + PR (nessun outbox: è una
   modifica di solo stato, non invia nulla a Telegram). Per annullare:
   `unarchive_cards`.
2. **Google Form**: nel campo *Card* (precompilato) l'utente antepone `x`
   all'id, es. `x20260806:1` (accettato anche `archivia 20260806:1`). Il Form
   obbliga a scegliere una *Qualità*: viene ignorata. `parse_form_csv` scarta
   queste righe (pattern rigoroso), quindi non contano come risposta;
   `apply_form_archive_requests` le legge la mattina dopo, in FASE 2-bis.
   L'idempotenza vive in `forms_state.json` con chiavi
   `archive|<timestamp>|<card_id>`: rileggere la stessa riga non riarchivia
   una carta ripristinata a mano.

**Limiti noti**: una richiesta per una carta inesistente viene ignorata
(ma consumata). Le carte archiviate contano ancora in «Carte mature» (è un
conteggio sul mazzo, non sul ciclo) — se serve escluderle, filtra
`c.get("archived")`. Il topic non viene liberato: il tag resta nel ledger, quindi non
sarà riproposto.

## Answer source tagging — FASE 3 and FASE 5

`update_card(state, card_id, quality, source="user")` tags every history
entry with its origin. This matters for the weekly summary:

- **FASE 2** (real callback from inbox) → `update_card(state, cid, q)`
  (default `source="user"`).
- **FASE 3** (forgotten-card auto-reset) → MUST pass `source="reset"`,
  i.e. `update_card(state, cid, 0, source="reset")`.

**FASE 5** (weekly summary, Mondays) MUST count only entries with
`h.get("source", "user") == "user"` for "Quiz risposti" and
"Qualità media". Without this filter, FASE 3 resets (always
`quality=0`) pollute the completion rate (→ 100 %) and crush the
average quality (→ 0.0) — this was the bug surfaced on 2026-05-25.
"Carte dimenticate" in the summary should count entries with
`source == "reset"` in the last 7 days.

Old history entries (pre-tag) have no `source` field and default to
`"user"` for backward compatibility; this slightly inflates the
"Quiz risposti" count during the first 7-day window after the upgrade
but self-corrects after one week.

### Weekly-summary counting — cohort metric (FASE 5, OVERRIDE)

The original spec computed `Quiz risposti: Y/Z` as *(user history rows in
the last 7 days) / (all quiz cards delivered in the last 7 days)*. That
ratio is **incoherent** and was surfaced as misleading on 2026-06-29:

- **Cohort mismatch** — the numerator counts answer *rows* (a ripasso of an
  old card adds a `user` row whose card is **not** in the denominator),
  while the denominator counts *cards*. Numerator and denominator are
  different populations, so the percentage is meaningless and can even
  exceed 100 %.
- **Raw-row counting** — ripasso reuses the original `card_id`, so one card
  answered three times over three weeks contributes three rows.

Compute the completion rate over **one cohort: the quiz cards delivered in
the trailing 7 days**, counting **distinct cards**, not rows:

```
cutoff = (today - 6 days)                       # YYYYMMDD prefix compare
cohort = [cid for cid in state["cards"]         # new cards delivered this week
          if cid[:8].isdigit() and cid[:8] >= cutoff_compact
          and not state["cards"][cid].get("archived")]   # archiviate: fuori
def answered(cid):                              # ≥1 genuine user answer, ever
    return any(h.get("source","user") == "user"
               for h in state["cards"][cid]["history"])
Z = len(cohort)                                 # quiz inviati (cards)
Y = sum(1 for cid in cohort if answered(cid))   # quiz risposti (distinct cards)
rate = round(100*Y/Z) if Z else 0               # bounded 0–100 %
quals = [h["quality"] for cid in cohort for h in state["cards"][cid]["history"]
         if h.get("source","user") == "user"]
avg_q = round(sum(quals)/len(quals), 1) if quals else 0.0
```

Notes:
- Count a cohort card as answered if it has **any** `user` entry (do not
  filter the entry by date): answers are credited the *morning after* they
  are given (poller → inbox → next routine's FASE 2), so an entry-date
  filter would drop yesterday's answers. The cohort (pill date) is the
  window; the answer can land a little later.
- Today's pill is **not** in the cohort — its cards are created in FASE 6,
  after FASE 5 runs — so it never drags the rate down.
- `Carte dimenticate` keeps its meaning: `source == "reset"` rows in the
  last 7 days (by entry date). `Carte mature` = cards with `interval > 21`.

A persistently low rate with healthy answering usually means answers are
being **lost upstream** (see "Telegram answer retrieval" below), not a
counting bug — check there before assuming the user simply skipped quizzes.

### Telegram answer retrieval — single-consumer invariant

Quiz answers reach the state only via `getUpdates` long-polling in
`poll.py`. Telegram tracks the confirmed-update offset **per bot token,
shared across every consumer of that token**: if a second process polls the
same bot, whoever calls `getUpdates` first confirms (deletes) the update
for everyone, so our poller silently sees nothing. This is the documented
cause of the intermittent "answers stop being credited" symptom
(2026-06-16 → 2026-06-29): a stale poller in another repo/deployment using
the same token was racing and usually winning. Resolved on 2026-06-29 by
switching to a brand-new bot (`@RadTeachingPills_bot`, id 8793723167) the
stale poller has no token for; a 4-tap test then captured 4/4 cleanly.
When swapping bots, **reset `telegram_state.json` to
`{"last_update_id": 0}`** — a new bot's update_id range can be lower than
the old stored offset, which would otherwise make the poller skip every
new answer. **Invariant: exactly one process may poll the bot
(`@RadTeachingPills_bot`).** If crediting goes intermittent again,
run the manual **Telegram Diagnose** workflow right after tapping a button
(`getMe` / `getWebhookInfo` / a **non-destructive `offset=last_update_id+1`
peek**); a pending update that the peek shows but the poller never captures,
or taps that vanish before a healthy poll sees them, points to a second
consumer — fix by stopping it or revoking + reissuing the bot token (then
update the `TELEGRAM_BOT_TOKEN` secret).

> **Never diagnose with `getUpdates(offset=-1)`.** Telegram documents a
> negative offset as "all previous updates will be forgotten": it forgets the
> pending answer server-side, so the diagnostic itself *destroys* the tap you
> are inspecting. This was the 2026-07-01 finding — the poller and delivery
> were healthy; the `offset=-1` peek in `diagnose.py` was silently dropping
> every tapped answer used to test it, which read as "crediting is broken."
> `diagnose.py` now peeks with the positive `last_update_id + 1` offset, which
> shows exactly what the next poll will fetch and consumes nothing.

## Quiz answers via Google Form (FASE 2-bis — OVERRIDE, since 2026-07-05)

Telegram inline-button answers stopped being credited again on 2026-07-02
(getUpdates returns 0 updates, offset frozen, no webhook set, correct bot —
the single-consumer race recurred even on the new bot). Decision 2026-07-05:
**the reliable answer channel is a Google Form**, read back through the
response Sheet via the Drive MCP. The Telegram plumbing (keyboards, poll.py,
workflows) stays untouched as a best-effort secondary path.

**Setup state:** `form_config.json` at the repo root holds
`{"prefill_url": "...&entry.NNNN={card_id}", "sheet_file_id": "..."}`.
**Until that file exists, the channel is not yet configured**: compose pills
as before (keyboard only) and skip FASE 2-bis. The user creates the Form once
(question 1: "Card", short text, required; question 2: "Qualità", multiple
choice, required — in THIS order, the CSV parser relies on it), links it
to a response Sheet, and provides the prefilled link; the session then
commits `form_config.json` (find `sheet_file_id` via Drive `search_files`).

**Qualità scale — form 1–6, SM-2 0–5 (decided 2026-08-04).** The live Form's
"Qualità" question was built with options **1–6**, not 0–5. The user chose to
keep it as-is, so `parse_form_csv` maps **form → SM-2 by subtracting 1**
(1→0, 2→1, 3→2, 4→3, 5→4, 6→5, clamped to 0–5). This aligns the Form with the
Telegram 0–5 buttons and the SM-2 `quality < 3 = forgotten` boundary (which
now sits between form-3 → q2/fail and form-4 → q3/pass). Do **not** "fix" this
subtraction back to a straight cast unless the Form itself is relabelled to
0–5. Consequently `form_row_key` is keyed on **timestamp + card_id only** (not
quality): the remap changed every parsed quality, so a quality-bearing key
would re-ingest all history. `forms_state.json` was migrated to the
timestamp|card_id scheme the same day. The 81 pre-migration answers keep their
original (un-shifted) scores in `sm2_state.json`; only answers from 2026-08-04
onward use the corrected mapping — the small legacy leniency self-corrects over
future reviews.

**Each morning, right after FASE 2 (inbox), when `form_config.json` exists:**

1. The *session* (not the sandboxed routine) downloads the response Sheet:
   `download_file_content(fileId=sheet_file_id, exportMimeType="text/csv")`
   → base64-decode → save to `/tmp/radiolearn/form.csv`. If the download
   fails, skip FASE 2-bis and flag it in the FASE-10 report — do not abort.
2. `routine.py` ingests it:

   ```python
   fstate, _ = load_forms_state()
   rows = parse_form_csv(open("/tmp/radiolearn/form.csv").read())
   fresh = [r for r in rows if form_row_key(r) not in fstate["processed_row_keys"]]
   for r in fresh:
       update_card(state, r["card_id"], r["quality"])   # source="user"
       answered_today.add(r["card_id"])
   fstate = mark_form_rows_local(fstate, [form_row_key(r) for r in fresh])
   # righe "x<card_id>" / "archivia <card_id>" = richieste di archiviazione
   archived, fstate, n_req = apply_form_archive_requests(state, fstate, open("/tmp/radiolearn/form.csv").read())
   ```

3. Ingest form rows **before** FASE 3, so form-answered cards land in
   `answered_today` and are not reset as no-shows.
4. Add `("forms_state.json", json.dumps(fstate, indent=2))` to the FASE-9
   `upserts` (before the outbox) whenever `fresh` **or `n_req`** is non-empty.

**Pill composition:** each quiz message keeps the 0–5 inline keyboard AND
gains one line under the spoiler block:
`link("📝 Registra 0–5", prefill_url.replace("{card_id}", card_id.replace(":", "%3A")))`
(MDV2 link URLs only escape `)` and `\`). Ripasso questions put the
*original* card_id in the link, same as in callback_data. Double-crediting
(tap + form for the same card) is accepted as rare and SM-2-tolerable.

Form answers are `source="user"`, so FASE 5 weekly stats count them with no
changes. The answered-morning-after semantics are identical to the inbox
path. Unlike Telegram updates, Sheet rows never expire and are never
consumed by a rogue second reader — idempotency lives in `forms_state.json`
(`processed_row_keys`, FIFO cap 5000), like `processed_update_ids`.

## Ripasso (FASE 6a) — cadenza e bundle (OVERRIDE spec)

Questa sezione **sostituisce** la regola della chat spec ("cadenza minima
7 giorni, 1 ripasso per pillola").

- **Cadenza minima**: `days_since_last_review >= 3` (≈ 2–3 pillole di
  ripasso a settimana).
- **Bundle**: usa `select_review_candidates(state, k=6)` per pescare
  fino a 6 carte (coda attiva `repetitions>=1` prima, poi backlog; dentro
  ogni coda `next_review` asc, `last_presented` asc, `ef` asc — vedi
  "FASE 3 — reset solo delle carte MOSTRATE").
- **Marcatura**: dopo aver composto il quiz chiama
  `mark_presented(state, new_card_ids + review_cids)`. Obbligatorio: senza
  questo FASE 3 non sa quali carte sono state davvero chieste.
- **Numero ripassi per pillola**: **6** (OVERRIDE dal 2026-08-17, scelta
  dell'utente: aumentare le carte di ripasso senza toccare la cadenza).
  Scendi sotto 6 solo se sono dovute meno di 6 carte.

  **Numeri onesti** (180 giorni, 4 carte nuove/giorno incluse, media su 12
  seed). Il tasso di risposta domina tutto, quindi ogni cifra va data col
  tasso accanto:

  | tasso risposta | k | mature | consolidate (≥2 ripassi) | toccate |
  |---|---|---|---|---|
  | 1.0 (ideale) | 3 | 26 | 80 | 83 |
  | 1.0 (ideale) | 6 | **84** | 97 | 97 |
  | 0.5 (reale) | 3 | 9.5 | 25 | 49 |
  | 0.5 (reale) | 6 | 9.7 | **48** | **94** |
  | 0.3 | 3 | 2.2 | 12 | 38 |
  | 0.3 | 6 | 1.3 | **25** | **73** |

  Al tasso reale dell'utente (36 % storico, 51 % nelle ultime 4 settimane)
  `k=6` **non** produce più carte mature di `k=3` — la differenza è dentro il
  rumore. Quello che raddoppia è il **consolidamento** (carte con ≥ 2 ripassi)
  e la **copertura**. È questa la giustificazione di `k=6`, non le carte mature.

  Non citare mai il numero "84 mature" senza specificare che vale solo a
  compliance 100 %.
- **Struttura di ogni ripasso**: identica a una Q nuova — domanda +
  A/B/C/D + `||spoiler con risposta + razionale||` + bottoni 0–5.
- **callback_data**: ogni ripasso riusa l'`original_card_id` della
  carta selezionata (`q|<orig_pill_id>|<orig_qidx>|<quality>`), NON un
  id nuovo. Lo SM-2 update atterra sulla carta originale.
- **last_review_inclusion_date**: aggiorna a `today.isoformat()` se hai
  incluso ≥ 1 ripasso, **anche** se per qualche carta selezionata la
  pillola originale è assente (404). Evita di ri-tentare ogni giorno.
- **Pillola totale**: 9–10 Q (6 ripassi + 3–4 nuove) nei giorni di
  ripasso; 3–4 Q nuove nei giorni senza ripasso.
- **Composizione contenuti**: per ogni carta di ripasso pesca il
  `pills_log/<orig_date>.md` originale e genera una Q&A nuova che
  indaghi lo stesso concetto da angolazione diversa (scenario clinico,
  fisiopatologia, DD, eccetera).

## Paper-derived pills (FASE 0 — route A, Google Drive)

The user can turn a scientific paper into the next day's pill by dropping
the PDF into the Google Drive folder **`RadioLearn-Papers`** (constant
`PAPERS_DRIVE_FOLDER`) on the connected account (dandrea.gabriele@gmail.com).
This is **FASE 0**: a pre-check that runs *before* topic generation. A paper
dropped on day D surfaces as day D+1's pill (the routine runs once each
morning) — this is the "replace the day-after pill" behaviour.

**Each morning, before FASE 6:**

1. Via the Google Drive MCP tools (the daily *session* has them; the
   sandboxed `routine.py` does **not**), resolve the folder once with
   `search_files` (`title = 'RadioLearn-Papers' and mimeType =
   'application/vnd.google-apps.folder'`), then list PDFs in it
   (`parentId = '<folder_id>' and mimeType = 'application/pdf'`). The Drive
   MCP rejects the Drive-API syntax `name = …` / `'<id>' in parents`.
2. Load `papers_state.json` (`load_papers_state()`); drop any file whose
   id is in `processed_file_ids`. If none remain → no paper today, proceed
   to the normal generated topic.
3. If ≥ 1 unprocessed PDF: pick the **oldest by `createdTime` (FIFO)** —
   exactly **one paper per day** (one-shot). Download it
   (`download_file_content` → base64 → save to the scratchpad → `Read` the
   PDF; `read_file_content` is an acceptable text-only fallback — on the web
   sandbox `Read` of a PDF fails without `pdftoppm`, so the fallback is the
   usual path). **Read 100 % of **Pill composition from a paper — sintesi ESTESA (OVERRIDE dal 2026-09-29).**

La regola precedente («estrai solo i punti essenziali») produceva sintesi
troppo scarne: il 2026-09-29 una review RadioGraphics di 15 pagine
(screening opportunistico in TC) è diventata un messaggio di concetto di ~6
righe più un elenco di soglie. **L'utente ha chiesto sintesi più ampie**: la
pillola da paper deve poter sostituire una prima lettura del lavoro, non
solo segnalarlo. Il paper viene consumato una volta sola (one-shot), quindi
quello che non entra nella pillola è perso.

- **Lunghezza**: la sintesi (esclusi quiz e connessioni) è di circa
  **900–1500 parole** in italiano, divisa in **più messaggi Telegram, uno per
  sezione** (vedi sotto). `send.py` spezza comunque i testi oltre 4096
  caratteri, ma un messaggio per sezione si legge meglio e non spezza a metà
  la formattazione. Scendi sotto le 900 parole solo per paper davvero brevi
  (lettera, case report), e dillo nel rapporto FASE 10.
- **Struttura obbligatoria** (un messaggio per blocco; i blocchi 1–2 possono
  stare insieme):
  1. **Scheda** — citazione completa, tipo di lavoro (review, studio
     originale retrospettivo/prospettico, trial, metanalisi, linee guida),
     popolazione/n, domanda clinica.
  2. **Contesto** — perché il problema conta, qual era lo stato
     dell'arte / la pratica corrente prima del lavoro.
  3. **Metodi essenziali** — per studi originali: disegno, n, standard di
     riferimento, protocollo di acquisizione, analisi. Per review: ambito e
     organizzazione del lavoro.
  4. **Contenuti / risultati** — **copri ogni sezione principale del paper**
     (una voce per sezione o per applicazione, 2–4 frasi ciascuna, non una
     riga), **con tutti i numeri rilevanti**: soglie, sens/spec, AUC, HR/OR,
     n, cutoff, percentuali. Se il paper ha una tabella riassuntiva, rendila
     come elenco.
  5. **Cosa c'è di nuovo** — cosa cambia rispetto alla pratica corrente
     (nuove soglie, criteri, segni, raccomandazioni).
  6. **Implicazioni pratiche** — come cambia la refertazione / il
     protocollo / la gestione; cosa fare lunedì mattina.
  7. **Limiti e cautele** — limiti dichiarati dagli autori e punti deboli
     evidenti (bias, generalizzabilità, evidenza ancora immatura).
  8. **Take-home** — 4–6 punti.
- **Sintetizza, non trascrivere**: parafrasi in italiano, niente frasi
  copiate in blocco; i numeri vanno riportati esatti.
- **Livelli**: profila ai 3 livelli come sempre, ma il livello regola lo
  **stile** (tecnicismo, quanto spiegare le basi), **non la lunghezza**. Per un
  paper fuori dominio (Livello-3) spiega di più le basi — la sintesi resta
  estesa.
- **Quiz**: **4–5** Q&A nuove (più materiale → più domande), distribuite su
  sezioni diverse del paper, con la struttura obbligatoria (A/B/C/D +
  `||spoiler||` + bottoni 0–5 + link Form), passate da `shuffle_quiz`.
  Nei giorni di ripasso restano i 6 ripassi: la pillola arriva a 10–11 Q.
- Connessioni multidisciplinari e immagini (opzionali) come nelle pillole
  normali.
- **Pill log**: `pills_log/<data>.md` contiene la **sintesi estesa completa**
  (stesse sezioni), non un riassunto del riassunto — serve per generare i
  ripassi futuri da angolazioni diverse.
- **Citation is mandatory and must be accurate**: authors / journal /
  year / DOI taken **from the paper itself**. Never invent a DOI/URL; if
  you add a link use the paper's own DOI or a `web_search`-verified
  landing page (never `requests.get`).

re (A/B/C/D + `||spoiler||` +
  buttons 0–5), anchored to the paper.
- **Citation is mandatory and must be accurate**: authors / journal /
  year / DOI taken **from the paper itself**. Never invent a DOI/URL; if
  you add a link use the paper's own DOI or a `web_search`-verified
  landing page (never `requests.get`).

**Mark the paper consumed in the FASE-9 set** with the pure
`pstate = mark_paper_local(pstate, file_id, pill_id, title)` and include
`papers_state.json` as an upsert in `build_delivery` (before the outbox);
record the topic with `source="paper"`. The Drive toolset has no move/delete
op, so idempotency lives entirely in `papers_state.json`; the folder may keep
accumulating PDFs harmlessly.

## Topic de-duplication & rotation ledger (FASE 6)

Audit on 2026-06-27 (40 pills): `mosaic-attenuation` ×4, `cmr-lge` ×4,
`reversed-halo-atoll` ×3, plus `uip-ipf` / `pe-ctpa` / `lirads-hcc` ×2;
~51 % torace and only **one** Livello-3 pill. Cause: no memory across
sessions. `topics_log.json` (backfilled from all prior pills) fixes this.

**Before choosing a generated topic (FASE 6b — skip on paper days):**

1. `ledger, tsha = load_topics_ledger()`.
2. `blocked = recent_topic_tags(ledger)` — **non riusare MAI un tag già
   presente nel ledger.** Scegli un concetto genuinamente diverso (tag nuovo),
   non un duplicato ri-angolato.

   **OVERRIDE dal 2026-08-17.** La regola era «non riusare un tag degli ultimi
   60 giorni», ed è degenerata in un calendario di riciclo: il 2026-08-17 la
   routine ha riproposto `hot-cross-bun-msa`, il secondo topic mai prodotto
   (2026-05-15), perché erano passati 94 giorni. L'utente se n'è accorto
   subito. Quel giorno 24 tag erano già usciti dalla finestra e il numero
   cresceva ogni giorno. Con 75 tag distinti su 87 pillole e un dominio
   radiologico che ne offre centinaia, **il default è ora bloccare tutto lo
   storico** (`days=None`). Passa un `days` esplicito solo se un giorno i
   topic davvero nuovi si esauriscono.
3. Balance with `domain_counts(ledger, days=7)` and steer the rotation:
   - cap `torace` (Livello 1) at **≤ 3 per rolling 7 days**;
   - guarantee **≥ 1 Livello-2 (RM addome)** and **≥ 1 Livello-3
     (RM altri distretti: neuro, MSK, testa-collo, pelvi, mammella)** per
     rolling 7 days. Livello 3 is the starved bucket — prioritise it.

**Always record the chosen topic in the FASE-9 set** (as the `topics_log.json`
upsert, before the outbox) with the pure helper:
`ledger = append_topic_entry(ledger, today_iso, tag, domain, level, source)`
— `source` is `"auto"` or `"paper"`. Use a short, stable, normalized
kebab-case `tag` (e.g. `crazy-paving`, `cmr-lge`) so future de-dup matches.

**Standardized `pills_log` front-matter** (keeps the ledger derivable): keep
the `**Topic:**` line and add directly under it
`<!-- meta: tag=<kebab>; domain=<torace|cardio|addome|aorta-vascolare|neuro|msk|altro>; level=<1|2|3>; source=<auto|paper> -->`.

## Secrets

The PAT and chat ID live only in the chat prompt. Do **not** commit them
anywhere in this repo. The receiver Action holds the Telegram bot token in
the repository secrets (`secrets.TELEGRAM_BOT_TOKEN`).

## Channels

- **Outbound to Telegram:** `outbox/<pill_id>.json` (envelope of Telegram
  Bot API method calls). The `send-to-telegram` workflow consumes and
  deletes the file.
- **Inbound from Telegram (best-effort):** `inbox/<YYYY-MM-DD>.json`
  (callbacks for quiz self-assessment). The `poll-telegram` workflow writes
  these. The daily routine reads, applies SM-2 updates, then deletes the
  file. Unreliable since 2026-07-02 (single-consumer race) — the primary
  answer channel is now the Google Form (see FASE 2-bis).
- **Inbound from Google Form (primary):** the Form's linked response Sheet
  (id in `form_config.json`), exported to CSV via the Drive MCP by the
  session each morning. **Form state:** `forms_state.json` (processed row
  keys — idempotency; Sheet rows are never deleted).
- **State:** `sm2_state.json` (cards + history + idempotency set).
- **Telegram state:** `telegram_state.json` (owned by the poller Action;
  the routine never writes it).
- **Topic ledger:** `topics_log.json` (one entry per pill; drives FASE 6
  de-duplication and domain/level rotation).
- **Paper queue (inbound):** Google Drive folder `RadioLearn-Papers` on
  the connected account (read via the Drive MCP by the session, not by
  the sandboxed `routine.py`). **Paper state:** `papers_state.json`
  (processed file ids — idempotency, since Drive has no move/delete op).

Never call `api.telegram.org` directly from the routine — sandbox blocks
it and the workflow already handles delivery. Never `git push` — the
integration is read-only; write via the Contents API only.
