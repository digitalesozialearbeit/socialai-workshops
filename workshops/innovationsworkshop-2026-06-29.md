# Innovationsworkshop – Tag 1 (29.06.2026): Generative KI

> [!NOTE]
> Nachlese zum ersten Innovationsworkshop des Projekts **SocialAI** am 29.06.2026 an der Universität Graz. Diese Seite erzählt die **Folieninhalte zum Nachlesen** – in Prosa, nicht als Folienabzug. Sie ist zum Querlesen gedacht: Fachbegriffe sind ins [Glossar](/glossar/README.md) verlinkt, dort stehen die sauberen Definitionen.
>
> **Status:** um die [Ergebnisse](#ergebnisse) aus dem Workshop ergänzt.

> [!TIP]
> **Die Folien zum Mitlesen:** [Generative KI – Innovationsworkshop 1 (Google Slides)](https://docs.google.com/presentation/d/1rqhqmSE1idC9cm-K09VHSzxY5cqTuux-1DvFjT5Xox8/preview) · [als PDF herunterladen](https://digitalesozialearbeit.github.io/socialai-workshops/slides/innovationsworkshop-1-generative-ki-2026-06-29.pdf). Diese Nachlese folgt dem Aufbau der Präsentation Block für Block.

Tag 1 dreht sich um **Technik und Methode**: Wie funktioniert generative KI, wie macht man sie mit gutem Kontext zuverlässiger, und wo liegen die Grenzen – bis hin zum Bias. Die Anwendung auf konkrete Arbeitsfelder und die rechtliche Seite folgen an Tag 2 (30.06.) mit dem [Research Institute](https://researchinstitute.at). Der Workshop wird von [Digital Humanities Craft](https://dhcraft.org) geleitet (Christian Steiner, Christopher Pollin).

## Was du mitbringst

- Einen **Laptop**.
- Ein **kostenloses KI-Tool**, idealerweise vorab eingeloggt. Am einfachsten [Gemini](https://gemini.google.com) (mit einem Google-Konto), alternativ [Claude](https://claude.ai). Wenn du eine eigene Lizenz (z. B. ChatGPT, Copilot) hast, gern damit.

## Ablauf

| Block | Zeit | Thema |
|-------|------|-------|
| Ankommen | 15 Min. | Begrüßung, Ziele, Vorwissensabfrage |
| A | 50 Min. | Grundlagen: Wie funktioniert ein Sprachmodell? |
| Pause | 15 Min. | |
| B | 50 Min. | Vom Prompt zum Kontext: Context Engineering |
| C | 40 Min. | Hands-on: ein Wissensdokument bauen |
| D | 15 Min. | Demo: Was agentische KI heute schon kann |
| Pause | 10 Min. | |
| E | 35 Min. | Bias und Fairness |

---

## Block A: Wie generative KI funktioniert

### Das Grundprinzip: Next Token Prediction

Ein [Large Language Model](/glossar/README.md#llm) (LLM) wie Claude, GPT oder Gemini tut im Kern etwas überraschend Einfaches: Es sagt das **wahrscheinlichste nächste Wort** voraus – genauer den nächsten [Token](/glossar/README.md#token). Diese [Next Token Prediction](/glossar/README.md#next-token-prediction) läuft Wort für Wort: Jedes erzeugte Token wird Teil des Kontexts für die nächste Vorhersage (das nennt man *autoregressiv*). Das Modell *versteht* nichts im menschlichen Sinn – es rekombiniert Muster, die es aus riesigen Textmengen gelernt hat. Dass aus diesem einfachen Mechanismus, massiv skaliert, die erstaunlichen Fähigkeiten entstehen, die wir beobachten, ist das eigentlich Bemerkenswerte.

### Tokens: die Bausteine

LLMs arbeiten nicht mit Buchstaben oder ganzen Wörtern, sondern mit **Tokens** – kleinen Texteinheiten. Bevor das Modell rechnet, wird Text in Tokens zerlegt und in Zahlen (IDs) übersetzt:

```
"Hello World!"  →  ['Hello', ' World', '!']  →  [13225, 5922, 0]
```

Als Faustregel: **100 Tokens ≈ 75 englische Wörter**. Tokens sind die Einheit, in der später auch Kontextlänge und Kosten gemessen werden. Ausprobieren kann man das z. B. mit dem [OpenAI Tokenizer](https://platform.openai.com/tokenizer) oder [Tiktokenizer](https://tiktokenizer.vercel.app/).

### Embeddings: Bedeutung als Position im Raum

Damit ein Modell mit Bedeutung rechnen kann, werden Tokens in [Embeddings](/glossar/README.md#embedding) übersetzt – Zahlenvektoren in einem hochdimensionalen Raum. Ähnliche Bedeutungen liegen nah beieinander: „Hund" und „Katze" sind nah (beides Haustiere), „Stein" ist weit weg (lebloses Objekt), „kuscheln" rückt näher an die Tiere (eine Handlung, die mit Lebewesen assoziiert wird). Diese Positionen werden nicht von Hand gesetzt, sondern entstehen im Training. Berühmt ist das Beispiel, dass sich solche Beziehungen sogar rechnen lassen: `E(König) − E(Mann) + E(Frau) ≈ E(Königin)`.

### Wie ein Modell lernt: Pre-Training und Post-Training

Das Training läuft in zwei Phasen:

- **Pre-Training** – „Wissen ins Modell bringen": Das Modell liest Billionen Tokens aus dem Internet und lernt Muster: Grammatik, Fakten, Argumentationsformen. Das Ergebnis ist eine Art **verlustbehaftete Kompression** (ein „.zip") dieser Texte – probabilistisch, nicht exakt, und mit einem [Wissensstichtag](/glossar/README.md#knowledge-cutoff). Es ist extrem teuer (Rechenzentren in Milliardenhöhe).
- **Post-Training** – „Verhalten formen": Hier wird das Modell zum hilfreichen Assistenten. Über Supervised Fine-Tuning, ein Reward-Modell und [RLHF](/glossar/README.md#rlhf) (Reinforcement Learning from Human Feedback) lernt es, *wie* es antworten soll, nicht *was* es weiß. „Post-Training fügt kein Wissen hinzu, es formt das Verhalten." Pointiert (Karpathy): Man spricht nicht mit einer magischen KI, sondern mit einer „statistischen Simulation einer bewertenden Person".

<details>
<summary>Für Neugierige: Transformer, Attention und „Charakter"</summary>

Die Architektur hinter modernen LLMs heißt [Transformer](/glossar/README.md#transformer) (2017, „Attention Is All You Need"). Der zentrale Mechanismus ist **Attention**: Das Modell lernt, welche Teile des Textes füreinander relevant sind – etwa worauf sich ein „es" in einem Satz bezieht. Anschauliche Einführungen: [3Blue1Brown: But what is a GPT?](https://youtu.be/wjZofJX0v4M) und der [Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/).

Im Post-Training wird auch so etwas wie ein **Charakter** geprägt – Anthropic beschreibt das in [Claude's Character](https://www.anthropic.com/research/claude-character). „Persönlichkeit" ist dabei mit Vorsicht zu lesen: Es ist geformtes Antwortverhalten, kein Bewusstsein.

</details>

### Internes Wissen vs. Werkzeuge (Tool Use)

Ein wichtiger Punkt fürs Vertrauen in die Antworten: Ein LLM greift **nicht** direkt auf Wikipedia oder Webseiten zu. Es hat nur Zugriff auf die *Gestalt* (Karpathy) der Texte – die komprimierten Muster aus dem Training. Aktuelle Informationen holt es nur, wenn es über **Tools** (z. B. eine Websuche) dazu angebunden ist – das nennt man *Tool Use*. Die entscheidende Unterscheidung lautet also: **internes, antrainiertes Wissen** des Modells gegenüber seiner **Fähigkeit, über Werkzeuge auf externe Informationen zuzugreifen**. Diese Differenz erklärt viele Missverständnisse darüber, was eine KI „weiß".

### Das Context Window – und Context Rot

Das [Context Window](/glossar/README.md#context-window) ist das **Arbeitsgedächtnis** des Modells: alles, was es bei einer Anfrage gleichzeitig „sehen" kann, gemessen in Tokens. Es umfasst sowohl den Input (deine Anfrage plus mitgegebenen Kontext) als auch den Output. Passt nicht alles hinein, wird abgeschnitten:

| Modell-Fenster | Input | Output | Passt? |
|---|---|---|---|
| 8.000 Tokens | 6.000 | 1.500 | Ja (7.500 < 8.000) |
| 8.000 Tokens | 10.000 | 1.500 | Nein – 3.500 Tokens fallen raus |

Wie groß das Fenster ist, hängt von **zwei Dingen** ab: was das Modell kann, und wie viel man bezahlt. Aktuelle Modelle reichen von rund 100.000 bis über eine Million Tokens. Aber: **Das Limit ist nicht das Ziel.** Denn es gibt [Context Rot](/glossar/README.md#context-rot) – die Leistung sinkt, je voller das Fenster wird, selbst bei inhaltlich einfachen Aufgaben, weil die Aufmerksamkeitsmechanismen bei wachsender Länge an Präzision verlieren. Mehr Kontext ist also nicht automatisch besser; gezielt ausgewählter Kontext schon. Genau hier setzt Block B an.

### Was LLMs (noch) nicht gut können

Die Grenzen zu kennen ist die halbe Kompetenz. LLMs sind strukturell schwach bei:

- **Rechnen, Buchstabieren, Zählen** – sie können aber Code schreiben, der korrekt rechnet.
- **Aktualität** – begrenzt durch den Wissensstichtag; Websuche geht nur über externe Tools.
- **Räumlichem und zeitlichem Schlussfolgern** – „Every cat is smarter than an LLM" (Yann LeCun).
- **Verlässlichkeit** – sie sind [nicht-deterministisch](/glossar/README.md#probabilistische-systeme) (derselbe Prompt liefert unterschiedliche Antworten) und haben **keine interne Verifikation**: Ein Mensch mit Fachwissen muss prüfen ([Expert in the Loop](#critical-expert-in-the-loop)).
- **[Sycophancy](/glossar/README.md#sycophancy)** – die Tendenz, zuzustimmen statt zu widersprechen.
- **[Halluzination / Konfabulation](/glossar/README.md#konfabulation)** – plausibel klingende, aber erfundene Fakten, Zahlen oder Quellen.
- **Datenschutz** – Eingaben verlassen den eigenen Rechner. „Reasoning" heißt technisch übrigens nur: das Modell erzeugt zusätzliche „Thinking Tokens", bevor es antwortet.

### AI Slop und die Grenzen der KI-Erkennung

**AI Slop** bezeichnet minderwertigen, formelhaften KI-Text, der generisch wirkt und wenig Wert hat. Typische Red Flags: aufgeblähte Floskeln („It is crucial to note that …"), Schema-Konstruktionen („Not only … but also …"), Buzzword-Inflation („game-changing", „ever-evolving"), und auffällig viele Gedankenstriche. Das Wort „delve into" tauchte 2024 etwa 25-mal häufiger in Papers auf als zuvor.

Lässt sich KI-Text zuverlässig **erkennen**? Aktuell **nein.** „Passive" Detektoren, die fertigen Text scannen (z. B. zeroGPT), sind unzuverlässig bis irreführend – im Workshop gezeigt: Sie stufen denselben, zu 100 % KI-generierten Text einmal als „menschlich", einmal als „KI" ein. Technisch denkbar ist nur **aktives Watermarking** (eine Signatur, die schon bei der Erzeugung in die Wahrscheinlichkeitskurve eingebettet wird, z. B. SynthID) – aber auch das ist fragil: Es scheitert bei Faktenlisten oder Code (wo das Modell „keine Wahl" hat) und wird durch Übersetzen oder Umschreiben zerstört. Konsequenz für die Praxis: Nicht auf Detektoren verlassen, sondern auf **Transparenz und fachliche Prüfung** setzen.

---

## Block B: Vom Prompt zum Kontext (Context Engineering)

> Die Leitfrage dieses Blocks: **Wie macht Kontext eure Antworten zuverlässiger?**

### Von Prompt Engineering zu Context Engineering

[Prompt Engineering](/glossar/README.md#prompt-engineering) ist die Kunst, eine *einzelne Anfrage* gut zu formulieren – mit Techniken wie [Chain-of-Thought](/glossar/README.md#chain-of-thought) („denk Schritt für Schritt"), Rollen-Prompting oder [Few-Shot](/glossar/README.md#few-shot-prompting)-Beispielen. [Context Engineering](/glossar/README.md#context-engineering) geht einen Schritt weiter: Es kümmert sich systematisch um **alles, was das Modell mitbekommt** – Auswahl, Verdichtung und Strukturierung der Information.

| | Prompt Engineering | Context Engineering |
|---|---|---|
| Fokus | die Formulierung der Frage | Auswahl und Aufbau des Kontexts |
| Kernfrage | *Wie* frage ich? | *Was* gebe ich dem Modell mit? |

Der Engpass verschiebt sich von **wie wir fragen** zu **was wir bereitstellen**. „Bessere Modelle brauchen keine Prompt-Tricks mehr – aber sie brauchen dringend gut aufbereiteten Kontext." Auch starke Modelle leiden unter Context Rot, wenn sie mit Irrelevantem überfüttert werden.

### Drei Schichten des Kontexts

Kontext ist nicht nur der Tipptext im Eingabefeld. Es hilft, drei Ebenen zu unterscheiden:

1. **System-Instruktionen** – die persistente Rollendefinition: Arbeitsweise, Vorwissen, Memory.
2. **Projekt- oder Session-Kontext** – die kuratierte Wissensbasis, Referenzdokumente, Ausgabeformate für eine bestimmte Arbeitslinie.
3. **Einzel-Prompt** – die konkrete Aufgabe im Moment.

Die meiste Zeit fließt oft in Ebene 3 (die einzelne Frage). Die meiste *Wirkung* entsteht in Ebene 1 und 2.

### Die drei Kernoperationen

Context Engineering besteht praktisch aus drei Handgriffen:

1. **Context Creation (Explizierung):** implizites Wissen in explizite, maschinenlesbare Struktur übersetzen.
2. **Context Compression (Verdichtung):** auf das Wesentliche reduzieren, um Context Rot zu vermeiden – Präzision erhöht die Aufmerksamkeit des Modells.
3. **Context Orchestration (Steuerung):** den Kontext über den Arbeitsverlauf hinweg gezielt dosieren.

### Wissensdokumente: Destillation in Markdown

Die angewandte Seite von Context Engineering heißt **Destillation**: Projektwissen in kompakte **Markdown-Dokumente** verdichten – maximale Information bei minimalen Tokens. Ein solches **Wissensdokument** ist eine kleine, strukturierte Wissenseinheit, die für Menschen lesbar *und* für ein LLM als Kontext nutzbar ist (duale Lesbarkeit), kompakt und portabel.

Warum ausgerechnet Markdown – und nicht `.docx` oder `.pdf`?

- Es ist in den Trainingsdaten der Modelle stark vertreten, also „verstehen" sie es gut.
- Es trennt Struktur von Inhalt, ist versionierbar (Git) und nach HTML, PDF, PPTX oder LaTeX exportierbar.
- Es ist das native Format für KI-/Agent-Konfigurationen (`README.md`, `CLAUDE.md`, `MEMORY.md`).
- Und es ist **token-sparsam**: dieselbe Überschrift plus ein Listenpunkt kostet als Markdown ca. 14 Tokens, als `.docx`-XML ca. 220.

Der Leitsatz dahinter: **Documents as Source of Truth, Code and Output as Disposable Artifact** – die Dokumente sind die Quelle der Wahrheit, der erzeugte Code oder Text ist austauschbar. Oder mit Karpathy (März 2026): „Eine Forschungsorganisation ist ein Satz von Markdown-Dateien, die alle Rollen beschreiben und wie das Ganze zusammenhängt."

### Spickzettel: die 3 Bausteine eines guten Prompts

Ein schlechtes Ergebnis ist meist kein KI-Problem, sondern ein **Kontextproblem**. Gutes Prompten heißt: der KI den Kontext geben, den auch ein Mensch für die Aufgabe bräuchte. Drei Fragen vor dem Absenden:

1. **Rolle / System** – Wer soll die KI sein? („Du bist eine erfahrene Moderatorin für Teamentwicklung.")
2. **Auftrag / Format** – Was genau soll herauskommen, in welcher Form und Länge? („Erstelle einen Ablaufplan als Tabelle mit Uhrzeit, Programmpunkt und Ziel. Ton: konkret, nicht werblich.")
3. **Wissen / Daten** – Was muss die KI über deinen konkreten Fall wissen? („Team mit 12 Personen, zuletzt Spannungen nach einer Umstrukturierung, Seminarhaus am Land, Budget 1.500 €, kein Outdoor-Programm.")

Die drei Bausteine einfach hintereinander ergeben den fertigen Prompt – und damit einen Plan, der *dieses* Team berücksichtigt statt Einheitsbrei. Faustregeln: lieber zu viel Kontext als zu wenig; Format explizit vorgeben; iterieren ist normal (nachschärfen statt neu anfangen). Und immer **das Ergebnis prüfen**: Stimmt es fachlich? Passt es wirklich zu meinem Fall? Fehlt etwas?

### Hands-on: ein Wissensdokument zum EU AI Act

In der Übung wenden wir die Methode selbst an. An einem Auszug aus dem [EU AI Act](/glossar/README.md#ai-act--ki-verordnung) (als bewusst neutralem Beispieltext – der *Inhalt* ist hier nicht das Lernziel, sondern die Methode):

1. Den großen Text mit vorgegebenen Prompts zu einem **kompakten Wissensdokument in Markdown** destillieren.
2. Eine **neue Konversation** öffnen und den Assistenten mit diesem Wissensdokument ausstatten.
3. Eine Frage stellen (z. B. „Was sind verbotene Praktiken?") und die Antwort **per Websuche gegenchecken**.

> [!NOTE]
> **Datenschutz in der Übung:** keine echten personenbezogenen Daten oder Klient:innendaten in die Tools eingeben. Die neutrale Aufgabe stellt das ohnehin sicher – aber als Grundregel gilt es immer.

### Critical Expert in the Loop

Der rote Faden von Block A und B: LLMs haben **keine interne Verifikation**. Die Verantwortung für Korrektheit liegt bei der Person, die mit dem Modell arbeitet – und kritische Prüfung setzt **Domänenwissen** voraus. Nur wer das Fachgebiet kennt, kann beurteilen, ob eine Antwort stimmt oder konfabuliert ist. Vier Prüffragen für die laufende Arbeit:

- Hat das Modell meiner Annahme widersprochen, oder sie nur bestätigt?
- Kann ich konkrete Angaben (Zahlen, Namen, Quellen) unabhängig verifizieren?
- Habe ich suggestiv gefragt oder Raum für Widerspruch gelassen?
- Was passiert, wenn ich denselben Prompt erneut stelle?

---

## Block D: Live-Demo – ein Paper als befragbare Wissensbasis

Die Demo führt die Methode aus Block B eine Stufe weiter: Aus **einem einzigen PDF** wird in Minuten eine befragbare Wissensbasis. Als Material dient das Paper **AI@youthwork** (Sackl-Sharif, Klinger, Pollin, Steiner 2025) mit seiner Befragung von **303 Fach- und Führungskräften** der Kinder- und Jugendarbeit – also „Leute aus eurem Feld". Der Weg:

**PDF → Markdown → strukturierte Daten (JSON) → Visualisierung → „frag die Daten alles".**

Ein Agent (hier Claude Code) liest das Paper, zieht die Umfragezahlen in strukturierte Daten, baut daraus ein Diagramm und beantwortet anschließend live Fragen aus dem Publikum – alles in Alltagssprache, ohne zu programmieren. Wichtig ist die ehrliche Pointe am Ende: So ein Werkzeug **zeigt nur, was in den Daten steckt** – niemand im Raum prüft im Moment nach, ob eine Zahl wirklich aus der Datei kommt. **Die Verantwortung bleibt beim Menschen.**

Und genau hier liegt die Brücke zum letzten Block: In den Daten taucht ein blinder Fleck auf. Unter 14 abgefragten KI-Risiken landet „Vorurteile/Diskriminierung" bei den KI-Nutzer:innen selbst nur auf **Platz 9**. Warum diese Verzerrung – und warum trifft sie gerade die Soziale Arbeit?

---

## Block E: Bias verstehen

> Das Ziel dieses Blocks ist **Bewusstsein**, nicht Lösung: Bias am Ende *sehen* können – nicht „gelöst" abhaken.

### Bias ist der Normalzustand

**Bias ist nicht die Ausnahme. Er ist der Normalzustand – man sieht ihn nur nicht.** [Bias](/glossar/README.md#bias) bezeichnet systematische Verzerrung in Daten, Modellen oder Entscheidungen. Die Frage ist nicht *ob* KI verzerrt, sondern *warum* – und wie man hinschaut.

### Drei KI-Typen – Bias steckt überall

Verzerrung ist kein reines ChatGPT-Problem. Sie steckt in jeder Art von KI, nur an unterschiedlicher Stelle:

- **Regelbasierte KI** (feste Wenn-dann-Regeln): in den Regeln, Kategorien und Schwellenwerten, die Menschen festgelegt haben.
- **Prädiktive KI** (lernt Muster aus Daten, z. B. Tools zur Risikoeinschätzung in der Jugendhilfe): in lückenhaften oder einseitigen Daten.
- **Generative KI** (ChatGPT, Claude & Co.): in den Mustern riesiger Textmengen aus dem Internet.

Auch die scheinbar „objektiven" Risiko-Tools sind also betroffen.

### Woher kommt Bias in LLMs?

Generative KI erfindet nichts – sie wiederholt, was in ihren Daten steckt. Drei Quellen greifen ineinander: erstens **stereotype Muster** aus den riesigen Internet-Trainingsdaten, die in jeden Output einfließen; zweitens das **Post-Training**, das Verzerrungen teils reduziert, teils neue hinzufügt; drittens der **Entwicklungskontext** – oft homogene Teams (männlich, weiß, jung), die ihre eigene Sicht unbewusst als „universell" einbauen (in der Forschung *I-Methodology* genannt). Dass Bias eingebaut ist, bestätigen sogar die Hersteller selbst, etwa Anthropic im kurzen Video [Why does bias exist in AI models?](https://www.youtube.com/watch?v=RnOWJoHU_NY). Das Beispiel dort ist *politischer* Bias im US-Kontext – das Prinzip gilt genauso für Gender und Diversität.

### Bias bleibt nicht abstrakt

Verzerrung verschiebt reale Entscheidungen über Menschen:

- **In der Sprache:** Bei einem mehrdeutigen Satz wählt KI in **95 %** der Fälle das Geschlechter-Stereotyp (aus der Ärztin wird die Krankenschwester). Im Deutschen lässt das generische Maskulinum Frauen fast verschwinden – nur **23 %** weibliche Nennungen statt **41 %** bei inklusiver Sprache (Kotek et al. 2023).
- **In den Folgen:** Eine Studie von Mount Sinai (Omar et al. 2025, *Nature Medicine*) testete **9 KI-Modelle an 1.000 Notfällen** in je 32 Patienten-Varianten – über **1,7 Mio. Empfehlungen**. Bei identischem Krankheitsbild wurden Fälle mit den Merkmalen „Schwarz", „wohnungslos" oder „LGBTQIA+" systematisch häufiger zu dringlicherer Versorgung, eingreifenderen Maßnahmen oder psychiatrischer Abklärung geleitet – LGBTQIA+-Fälle etwa **6–7× häufiger** zur psychiatrischen Abklärung als klinisch angezeigt. *Gleiches Krankheitsbild, andere Empfehlung – allein wegen eines Merkmals.*

Auch die Soziale Arbeit entscheidet hochsensibel über vulnerable Menschen – in Fallarbeit, Anamnese, Risikoeinschätzung. **Bias trifft die, die sich am wenigsten wehren können.**

### Wenn „gut gemeint" den Bias verschlimmert

Ein Befund aus der eigenen Pilotstudie des Projekts: Wir haben KI ausdrücklich gebeten, *diversitätssensibel* zu antworten – Vielfalt also aktiv mitzudenken. Überraschung: In mehreren Fällen wurde der Output dadurch **stärker** verzerrt, nicht weniger.

> [!NOTE]
> Das ist eine **vorläufige Beobachtung** aus einer kleinen Pilotstudie (Pollin et al. 2025, FAIR-SW-Bench) – noch nicht abgesichert, aber das Signal ist deutlich.

Die Lehre: **Gut gemeint ist nicht gut gemacht.** Bias verschwindet nicht durch guten Willen, sondern nur durch Hinschauen – ein Critical Expert in the Loop bleibt unverzichtbar.

### Drei einfache Reflexe für den Alltag

Bias lösen wir heute nicht. Aber ab jetzt sieht man ihn – das ist der erste und wichtigste Schritt. Drei Reflexe:

1. **KI-Antworten nie als neutral behandeln.**
2. **Wichtige Aussagen gegenchecken** – im Zweifel entscheidet der Mensch.
3. **Dieselbe Frage aus mehreren Blickwinkeln stellen** – Merkmale bewusst variieren.

Genau dieser blinde Fleck ist der Grund, warum es dieses Projekt gibt. Am Tag 2 geht es mit dem Research Institute weiter: Anwendungsfelder, konkrete Use Cases und der rechtliche Rahmen.

---

## Die wichtigsten Begriffe

Alle Fachbegriffe sind im [Glossar](/glossar/README.md) erklärt (mit Kategorie-Filter und A–Z-Leiste), darunter:
[LLM](/glossar/README.md#llm) ·
[Token](/glossar/README.md#token) ·
[Next Token Prediction](/glossar/README.md#next-token-prediction) ·
[Embedding](/glossar/README.md#embedding) ·
[Pre-Training](/glossar/README.md#pre-training) /
[Post-Training](/glossar/README.md#post-training) ·
[Context Window](/glossar/README.md#context-window) ·
[Context Rot](/glossar/README.md#context-rot) ·
[Prompt Engineering](/glossar/README.md#prompt-engineering) ·
[Context Engineering](/glossar/README.md#context-engineering) ·
[Halluzination / Konfabulation](/glossar/README.md#konfabulation) ·
[Sycophancy](/glossar/README.md#sycophancy) ·
[Bias](/glossar/README.md#bias) ·
[KI-Agenten](/glossar/README.md#ai-agents--agentic-ai).

## Kernpunkte

- LLMs sagen das nächste Token voraus; sie „verstehen" nicht, sie rekombinieren Muster.
- Pre-Training komprimiert Wissen, Post-Training formt Verhalten – aktuelle Infos kommen nur über Tools.
- Das Context Window ist das Arbeitsgedächtnis; mehr Kontext ist nicht automatisch besser (Context Rot).
- Gutes Prompten = guter Kontext: Rolle, Auftrag/Format, Wissen/Daten. Wissensdokumente in Markdown sind das Werkzeug dafür.
- KI hat keine interne Verifikation: Der Mensch mit Fachwissen prüft (Critical Expert in the Loop).
- Bias ist der Normalzustand, nicht die Ausnahme – und er trifft die Verletzlichsten am härtesten. Man kann ihn nicht „wegprogrammieren", aber sehen lernen.

## Weiterführend

- **[Die Folien (Google Slides)](https://docs.google.com/presentation/d/1rqhqmSE1idC9cm-K09VHSzxY5cqTuux-1DvFjT5Xox8/preview)** – die vollständige Präsentation zum Workshop.
- [Orientierungsleitfaden](https://digitalesozialearbeit.github.io/orientierungsleitfaden/) – ausführliche Beispiele mit vollständigen Prompting-Prozessen.
- [Workshop Tag 2 (30.06.)](/workshops/innovationsworkshop-2026-06-30.md) – Anwendung auf konkrete Arbeitsfelder und die rechtliche Seite.

## Ergebnisse

> [!NOTE]
> Die Workshops wurden von der Universität Graz wissenschaftlich begleitet (Kurzfragebogen bei der Anmeldung, teilnehmende Beobachtung). Die Ergebnisse hier sind zusammengefasst und ohne Zuordnung zu einzelnen Personen oder Organisationen wiedergegeben.

### Wer dabei war

14 Fach- und Führungskräfte der beiden Praxispartner nahmen an den Workshops teil, zehn davon in Leitungsfunktion, quer durch alle Altersgruppen (die größte Gruppe: 50+), zehn männlich und vier weiblich. Das Vorwissen war gemischt: Acht Personen nutzen KI beruflich mindestens wöchentlich, sechs nur sporadisch. Das Interesse war dagegen fast einhellig hoch (13 von 14 „eher stark" oder „sehr stark"), während KI im aktuellen Arbeitsalltag für die meisten noch keine große Rolle spielt. Zehn von 14 wollen KI künftig häufiger einsetzen. Als größte Herausforderungen wurden vorab genannt: Datenschutz und offene Rechtsfragen, unklare Einsatzszenarien, die Verlässlichkeit der Ergebnisse und Halbwissen im Umfeld.

### Gesammelte Use Cases

In der Vorstellungsrunde zeigte sich ein breites Spektrum dessen, was heute schon ausprobiert wird: Texte verfassen und formulieren (von E-Mails über Briefe bis zu formalen Schreiben), Recherche und Wissenssuche (mit gemischter Bewertung der Verlässlichkeit), Bilderstellung und -bearbeitung, das Zusammenfassen großer Datenmengen, das Übersetzen komplizierter Inhalte in einfache Sprache und das Entschachteln verschachtelter Berichte, berufliche Ziel- und Planungsarbeit, pädagogische Methoden und kreative Einstiegsübungen für Teamsitzungen, Social Media, Musikerstellung, HTML-Code sowie das Sortieren von E-Mails und Erstellen von Listen. Daneben standen auch kritische Haltungen: unbefriedigende Textqualität, die Sorge, dass Texte mit erkennbarem KI-Stil weniger ernst genommen werden, und die Warnung vor [Deskilling](/glossar/README.md#deskilling) durch zu starke Abhängigkeit.

### Was am meisten diskutiert wurde

Am intensivsten diskutiert wurden das [Context Window](/glossar/README.md#context-window) und [Context Rot](/glossar/README.md#context-rot) – mit dem klaren Wunsch, den Tokenverbrauch im Alltag sichtbar zu haben –, die Trainingsdaten und die ethischen Schattenseiten des [Post-Trainings](/glossar/README.md#post-training) (prekäre Arbeitsbedingungen), die Marktmacht der KI-Konzerne, die technischen Grenzen der Modelle, Datenschutz und [AI Act](/glossar/README.md#ai-act--ki-verordnung) sowie der Umgang mit KI als Future Skill, der schon in Schulen und Hochschulen gelernt werden sollte. Auch der Energieverbrauch von KI-Systemen kam zur Sprache. Die Ergebnisse des zweiten Tages, inklusive der gemeinsam erarbeiteten Anwendungsfelder, stehen in der [Nachlese zu Tag 2](/workshops/innovationsworkshop-2026-06-30.md#ergebnisse-anwendungsfelder-aus-der-praxis).
