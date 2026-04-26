# lazycvs — Lightweight CVS TUI Client

## Specification v1.0 (TUI)

**Implementierungsstand**: Schritt 1-3 gebaut, Schritt 4 teilweise, Schritt 5 teilweise.
Dieses Dokument reflektiert den tatsächlichen Projektstand inklusive Features
die über die ursprüngliche Spec hinausgehen.

---

## 1. Projektziel

Ein leichtgewichtiger, plattformübergreifender CVS-Client mit Terminal-UI,
inspiriert von lazygit. Der Client löst die häufigsten Schmerzpunkte:
kryptische Kommandozeilen-Ausgaben, unübersichtliche Konflikte, verwaiste
Verzeichnisse und fehlende visuelle Übersicht.

### Designprinzipien

- **Single Binary**: Eine ausführbare Datei, keine externen Dependencies außer `cvs`
- **Zero Config**: Erkennt automatisch CVS-Working-Copies im aktuellen Verzeichnis
- **Terminal-native**: Läuft überall wo ein Terminal ist — lokal, über SSH, in tmux
- **Keyboard-first**: Alle Aktionen per Tastatur, Maus optional
- **CVS bleibt CVS**: Kein Wrapper der CVS-Verhalten ändert — nur bessere Darstellung
- **Editor-Integration**: Diffs und Merges werden im konfigurierten Editor bearbeitet

### Warum TUI

- **Transport**: läuft direkt über SSH/tmux, kein Port-Forwarding nötig
- **Overhead**: Terminal-Escapes statt HTTP-Server + Templates
- **Latenz**: sofortige Reaktion, kein Round-Trip pro Aktion
- **Editor-Integration**: nahtlos via `$EDITOR` und konfiguriertem Diff/Merge-Tool
- **Zielgruppe**: Terminal-/vim-/Emacs-Nutzer die ihre Hände nicht von der Tastatur nehmen wollen

---

## 2. Systemarchitektur

### Stack

| Komponente        | Technologie                  | Begründung                                |
|-------------------|------------------------------|-------------------------------------------|
| Backend           | Go (1.22+)                   | Single Binary, Cross-Compilation          |
| TUI Framework     | Bubble Tea (charmbracelet)   | Composable, Elm-artig, gut maintained     |
| TUI Components    | Bubbles + Lip Gloss          | Fertige Widgets (List, Table, Viewport)   |
| Config            | `BurntSushi/toml`            | Einzige externe Go-Dependency (außer TUI) |
| CVS Integration   | `os/exec` → `cvs` CLI       | Nutzt installiertes CVS                   |
| Fuzzy-Suche       | `sahilm/fuzzy`               | Fuzzy-Matching für Dateisuche             |

### Architektur-Diagramm

```
┌─────────────────────────────────────────────────────┐
│  Terminal (iTerm, Gnome Terminal, tmux, SSH)         │
│  ┌───────────────────────────────────────────────┐  │
│  │ Bubble Tea TUI                                │  │
│  │  ┌─────────┐ ┌──────────┐ ┌───────────────┐  │  │
│  │  │ Tab 1   │ │ Tab 2    │ │ Tab 3/4       │  │  │
│  │  │ Tree    │ │ Favorites│ │ History/Diff  │  │  │
│  │  └─────────┘ └──────────┘ └───────────────┘  │  │
│  │  ┌───────────────────────────────────────────┐│  │
│  │  │ Console (persistent across tabs)          ││  │
│  │  └───────────────────────────────────────────┘│  │
│  └───────────────────────────────────────────────┘  │
└────────────────────┬────────────────────────────────┘
                     │ in-process (kein HTTP)
┌────────────────────┴────────────────────────────────┐
│  CVS Data Layer (UI-frei, pure Datenstrukturen)     │
│  ┌──────────────────────────────────────────────┐   │
│  │ Executor (sync.Mutex, Timeout, CommandLog)   │   │
│  │ Parser (stdout → Go-Structs)                 │   │
│  │ ValidatePath (Symlink-Prüfung)               │   │
│  └──────────────────────────────────────────────┘   │
└────────────────────┬────────────────────────────────┘
                     │ exec
┌────────────────────┴────────────────────────────────┐
│  CVS CLI + Working Copy                             │
└─────────────────────────────────────────────────────┘
```

**Kein HTTP-Server**: Die TUI ruft den CVS-Layer direkt auf — keine
Serialisierung, kein JSON, kein Template-Rendering. Der Mutex im Executor
schützt trotzdem gegen Races (z.B. wenn ein Background-Refresh läuft
während der User eine Aktion auslöst).

### Architektur-Prinzip: Bubble Tea Model-Update-View

Bubble Tea folgt dem Elm-Pattern:

```go
type Model struct {
    activeTab    int              // 0=tree, 1=favorites, 2=staged, 3=history, 4=diff
    tree         TreeModel        // linke Spalte: Verzeichnisbaum
    files        FileListModel    // rechte Spalte: Dateiliste
    console      ConsoleModel     // untere Spalte: Kommando-Log
    favorites    FavoritesModel   // Tab 2
    staged       StagedModel      // Tab 3: selektierte Dateien + Commit
    history      HistoryModel     // Tab 4
    diff         DiffModel        // Tab 5
    cvs          *CVSExecutor     // CVS Data Layer
    config       *Config
    width        int              // Terminalgröße
    height       int
    focusedPanel Panel            // tree, files, console
}

type Msg interface{}  // Events

func (m Model) Update(msg Msg) (Model, tea.Cmd)  // State-Änderung
func (m Model) View() string                      // Rendering
```

### Verzeichnisstruktur

```
lazycvs/
├── main.go                  # Einstiegspunkt, CLI-Flags
├── tui/
│   ├── app.go               # Root Model, Tab-Switching, Layout
│   ├── tree.go              # Tree-Panel (Verzeichnisbaum)
│   ├── filelist.go          # File-Panel (Dateiliste mit Status)
│   ├── console.go           # Console-Panel (Kommando-Log)
│   ├── favorites.go         # Favorites-Tab
│   ├── staged.go            # Staging-Tab (Commit-Vorbereitung)
│   ├── history.go           # History-Tab (Revisionsliste + Content)
│   ├── diff.go              # Diff-Tab (Inline-Diff-Ansicht)
│   ├── search.go            # Fuzzy-Suche (fd/rg Integration)
│   ├── dialog.go            # Modale Dialoge (Commit, Confirm, etc.)
│   ├── keys.go              # Keybinding-Definitionen
│   └── styles.go            # Lip Gloss Styles (Farben, Borders)
├── cvs/
│   ├── executor.go          # CVS-Kommandos ausführen (mit Mutex + Timeout)
│   ├── parser.go            # Update-Ausgabe parsen
│   ├── diff.go              # Unified-Diff parsen
│   ├── log.go               # cvs log parsen
│   ├── annotate.go          # cvs annotate parsen
│   ├── conflict.go          # Konfliktmarker parsen
│   ├── commandlog.go        # Ringbuffer
│   └── types.go             # Alle Datenstrukturen
├── fs/
│   ├── compare.go           # Local vs. Server Vergleich
│   └── scanner.go           # Working Copy scannen, Binärerkennung
├── config/
│   ├── config.go            # Config laden/speichern (TOML)
│   └── types.go             # Config-Datenstrukturen
├── go.mod
└── Makefile
```

`cvs/` und `config/` sind reine Datenschichten — UI-frei. Sie produzieren
nur Go-Structs und werden von `tui/` read-only konsumiert. Diese Trennung
ist eine harte Regel: kein Rendering/Formatting im CVS-Layer.

---

## 3. UI-Layout

### Grundlayout (alle Tabs)

Zwei Layout-Varianten, umschaltbar mit `v`:

**Variante A — Dirs + Files** (default):

```
┌──────────────────────────────────────────────────────────────┐
│  lazycvs  [1:tree] [2:fav] [3:staged] [4:history] [5:diff]   │
├──────────────────────┬───────────────────────────────────────┤
│                      │                                       │
│  Verzeichnisbaum     │  Dateiliste                           │
│  (nur Dirs)          │  (Flat / Sub / Tree)                  │
│                      │                                       │
├──────────────────────┴───────────────────────────────────────┤
│  Console                                                     │
├──────────────────────────────────────────────────────────────┤
│  d:diff  c:commit  u:update  h:history  v:details  ?:help    │
└──────────────────────────────────────────────────────────────┘
```

**Variante B — TreeViewDetails** (Taste `v`):

```
┌──────────────────────────────────────────────────────────────┐
│  lazycvs  [1:tree] [2:fav] [3:staged] [4:history] [5:diff]   │
├──────────────────────┬───────────────────────────────────────┤
│                      │                                       │
│  Voller Baum         │  Diff-Vorschau                        │
│  (Dirs + Dateien)    │  (der fokussierten Datei)             │
│                      │                                       │
├──────────────────────┴───────────────────────────────────────┤
│  Console                                                     │
├──────────────────────────────────────────────────────────────┤
│  d:diff  c:commit  u:update  h:history  v:files  ?:help      │
└──────────────────────────────────────────────────────────────┘
```

In Variante B zeigt der linke Baum den vollen Verzeichnisbaum inklusive
Dateien (wie Eclipse CVS). Die rechte Spalte zeigt automatisch den Diff
der fokussierten Datei als Vorschau. `v` wechselt zurück zu Variante A.

Variante A ist zum Navigieren und Selektieren. Variante B ist zum schnellen
Durchschauen von Änderungen — man scrollt durch den Baum und sieht rechts
sofort den Diff jeder Datei.

**Vier Bereiche**:
- **Tab-Bar** (oben): Tabs durchschalten mit `1`-`5` oder `Tab`
- **Linke Spalte**: Nur Verzeichnisse — Tree (Tab 1), Favorites (Tab 2), Staged files (Tab 3), Revisionsliste (Tab 4)
- **Rechte Spalte**: Dateien + Details — Dateiliste (Tab 1/2), Commit-Message (Tab 3), Content/Diff (Tab 4/5)
- **Console** (unten): Persistenter Kommando-Log, in allen Tabs sichtbar
- **Keybar** (unterste Zeile): Kontextabhängige Keybindings

**Prinzip**: Links navigiert man (Verzeichnisse, Favoriten, Revisionen).
Rechts arbeitet man (Dateien ansehen, selektieren, Aktionen ausführen).
Keine Dateien in der linken Spalte — nur Verzeichnisse mit Status-Badges.

**Fokus**: `Tab` wechselt den Tab, `Ctrl+H/L` oder `[`/`]` wechselt den
Fokus zwischen linker und rechter Spalte, `Ctrl+J` springt zur Console.

### Größenanpassung

```go
func (m Model) layout() (leftWidth, rightWidth, consoleHeight int) {
    leftWidth = m.width / 3
    if leftWidth < 25 { leftWidth = 25 }
    if leftWidth > 40 { leftWidth = 40 }
    rightWidth = m.width - leftWidth - 1  // 1 für Border
    consoleHeight = 6  // default: 6 Zeilen
    // Ctrl+K/Ctrl+Shift+K vergrößert/verkleinert Console
    return
}
```

---

## 4. Tabs

### Tab 1 — Tree View

Linke Spalte zeigt nur Verzeichnisse (keine Dateien) mit aggregierten
Status-Badges. Rechte Spalte zeigt die Dateien des ausgewählten
Verzeichnisses in einer von drei Ansichten.

**Linke Spalte — Verzeichnisbaum (nur Verzeichnisse)**:

```go
type TreeModel struct {
    root        *TreeNode
    cursor      int
    expanded    map[string]bool
    selected    map[string]bool  // selektierte Dateien (für Commit)
}

type TreeNode struct {
    Path        string
    Name        string
    Children    []*TreeNode      // nur Unterverzeichnisse
    StatusCount StatusCount      // aggregiert über alle Dateien darin
    IsStale     bool             // verwaistes Verzeichnis
}

type StatusCount struct {
    Modified   int
    Conflict   int
    Untracked  int
    Updated    int
    Stale      int
}
```

**Darstellung** — der Baum zeigt nur Verzeichnisse, jedes mit seinem
aggregierten Status. Man sieht auf einen Blick wo etwas los ist:

```
 Tree
 > team-checkout/
 v project-alpha/          2M 1C
   v reports/                   1M 1C
   > meetings/                    1M
   > organization/
 > project-beta/
 > conference-CLEF-26/
 > workshop-PAN-26/                        3M
 > legacy-project/         stale
```

Keine Dateien im Baum — nur Verzeichnisse mit Badges. Der Badge `1M 1C`
sagt: "hier gibt es eine geänderte und eine konfliktbehaftete Datei".
Man navigiert zum Verzeichnis und schaut rechts in die Details.

**Navigation**:
- `j`/`k` oder Pfeiltasten: Hoch/Runter
- `Enter` oder `l`: Verzeichnis aufklappen
- `h`: Verzeichnis zuklappen / eine Ebene hoch
- `gg`/`G`: Zum Anfang / Ende
- `/`: Fuzzy-Suche starten
- `Space`: Alle geänderten Dateien im Verzeichnis selektieren (für Commit)

**Rechte Spalte — Datei-Panel (drei Ansichten)**:

Die rechte Spalte zeigt die Dateien des links ausgewählten Verzeichnisses.
Drei Ansichten, umschaltbar mit `f`/`s`/`t`:

**Flat (`f`)** — nur Dateien direkt in diesem Verzeichnis:

```
 Files — reports/ (flat)
 [x] M  report2026.tex          14 KB  Apr 23
 [x] C  report-lit.bib         2.1 KB  Apr 23
 [ ] ?  .DS_Store                         6 KB  Apr 22
 [ ] ?  report.aux                       1.2 KB  Apr 23
 [ ]    report2025.tex          12 KB  Mar 15
 [ ]    old-notes.md                    800 B   Jan 10
```

**Sub (`s`)** — Dateien + Unterverzeichnisse gruppiert (wie `vc-dir`):

```
 Files — project-alpha/ (sub)
 reports/                                1M 1C
   [x] M  report2026.tex                14 KB
   [x] C  report-lit.bib               2.1 KB
 meetings/                                 1M
   [ ] M  minutes-2026-04.tex                    3.2 KB
 organization/
        budget.xlsx                               45 KB
```

**Tree (`t`)** — als aufklappbarer Subbaum:

```
 Files — project-alpha/ (tree)
 v reports/                              1M 1C
   [x] M  report2026.tex                14 KB
   [x] C  report-lit.bib               2.1 KB
 > meetings/                               1M
 > organization/
```

**Default-Ansicht**: Flat wenn das Verzeichnis keine Unterverzeichnisse hat,
Sub wenn es welche hat. Der User kann jederzeit umschalten.

```go
type FileListModel struct {
    dir       string          // aktuell ausgewähltes Verzeichnis
    files     []FileEntry     // Dateien in diesem Verzeichnis
    subDirs   []SubDirGroup   // Unterverzeichnisse mit ihren Dateien
    cursor    int
    mode      FileViewMode    // Flat, Sub, Tree
    selected  map[string]bool // selektierte Dateien (shared mit TreeModel)
}

type FileViewMode int
const (
    FileViewFlat FileViewMode = iota
    FileViewSub
    FileViewTree
)

type SubDirGroup struct {
    Dir     string
    Files   []FileEntry
    Status  StatusCount
    Expanded bool  // nur für Tree-Modus
}
```

**Selektion**:

`Space` selektiert jede Datei unabhängig vom Status. Die Filterung auf
passende Dateien passiert erst im Staging-Tab (Tab 3) wenn man eine
Aktion wählt. Die Selektion bleibt bestehen wenn man zwischen
Verzeichnissen navigiert — man kann Dateien aus verschiedenen
Verzeichnissen sammeln.

- `Space` auf eine Datei → togglet diese Datei (jeder Status)
- `Space` auf ein Verzeichnis (links) → selektiert alle Dateien darin
- Selektierte Dateien zeigen `[x]`, nicht selektierte `[ ]`
- In der linken Spalte zeigt ein `●` an welche Verzeichnisse selektierte Dateien enthalten
- `c` oder `3` wechselt zu Tab 3 (Staging) wo man die Aktion wählt

```
 Tree                                Files — reports/ (flat)
 > team-checkout/                    [x] M  report2026.tex
 v project-alpha/  ●        [x] C  report-lit.bib
   v reports/  ●  1M 1C    [x] ?  .DS_Store
   > meetings/      1M     [ ]    report2025.tex
 > project-beta/
                                     3 files selected → [c] staged
```

**Status-Farben**:

| Status | Farbe  | Bedeutung                    |
|--------|--------|------------------------------|
| M      | Blau   | Lokal geändert               |
| C      | Rot    | Merge-Konflikt               |
| U      | Grün   | Vom Server aktualisiert      |
| ?      | Grau   | Nicht unter Versionskontrolle|
| !      | Gelb   | Verwaistes Verzeichnis       |

### Tab 2 — Favorites

Linke Spalte zeigt die konfigurierten Favoriten statt des vollen Baums.
Rechte Spalte zeigt die Dateien des ausgewählten Favoriten — mit denselben
drei Ansichten (Flat/Sub/Tree) wie in Tab 1.

```go
type FavoritesModel struct {
    favorites []FavoriteEntry
    cursor    int
}

type FavoriteEntry struct {
    Config      FavoriteDir  // aus Config
    StatusCount StatusCount  // live via cvs -q update -n
    Loading     bool         // Status wird gerade geladen
}
```

**Darstellung**:

```
 Favorites                        Files — Project Alpha — Reports (sub)
 ● Project Alpha — Reports    1M 1C     reports/
 ● Project Alpha — Meetings     1M        [x] M  report2026.tex
 ● Project Beta — Notes    ok        [x] C  report-lit.bib
   CLEF 26               ok
   PAN 26                3M
                                  2 files selected
 + add favorite
```

**Keybindings** (zusätzlich zu den Standard-Bindings):
- `+`: Favorit hinzufügen (Dialog: Pfad eingeben oder aus Tree wählen)
- `-`: Ausgewählten Favoriten entfernen
- `Enter`: Dateien des Favoriten in der rechten Spalte anzeigen
- `f`/`s`/`t`: Ansichtsmodus wechseln (wie in Tab 1)

### Tab 3 — Staged (Aktions-Hub)

Zeigt alle mit `Space` selektierten Dateien aus allen Verzeichnissen.
`Space` selektiert jede Datei unabhängig vom Status — die Filterung
passiert erst wenn man eine Aktion wählt.

Die Tab-Leiste zeigt die Anzahl: `[3] Staged (4)`.

```go
type StagedModel struct {
    files       []StagedFile
    cursor      int
    action      StagedAction   // None, Commit, Update, Add, Delete, Ignore, Revert
    message     string         // Commit-Message (nur bei Commit)
    focusMsg    bool           // Fokus auf Message-Feld
    filtered    []StagedFile   // nach Aktionswahl: nur passende Dateien
}

type StagedAction int
const (
    ActionNone StagedAction = iota
    ActionCommit       // c — nur M, C (resolved)
    ActionUpdate       // u — alle
    ActionForceUpdate  // U — nur M (überschreibt lokal)
    ActionAdd          // a — nur ?
    ActionDelete       // D — nur getrackte Dateien
    ActionIgnore       // i — nur ?
    ActionRevert       // r — nur M
)

type StagedFile struct {
    Path       string
    Status     string  // M, C, ?, (leer)
    Dir        string  // Herkunftsverzeichnis
    Size       int64
    Selected   bool    // kann im Staging-View deselektiert werden
}
```

**Phase 1 — Dateien selektieren (in Tab 1 oder 2)**:

`Space` auf jede Datei, egal welcher Status. Man sammelt eine Auswahl:

```
 Tree                              Files — reports/ (flat)
 > team-checkout/                  [x] M  report2026.tex
 v project-alpha/  ●      [x] C  report-lit.bib
   v reports/  ●         [x] ?  .DS_Store
   > meetings/           [ ]    report2025.tex

                                   3 files selected
```

**Phase 2 — Aktion wählen (in Tab 3)**:

`c` oder `3` wechselt zu Tab 3. Dort sieht man alle selektierten Dateien
und wählt eine Aktion:

```
 Staged (4 files)                  Action:
 reports/                  c  commit
   [x] M  report2026.tex            u  update
   [x] C  report-lit.bib            U  force update (überschreibt lokal)
   [x] ?  .DS_Store                  a  add to CVS
 meetings/                  D  delete (cvs remove)
   [x] M  minutes-2026-04.tex        i  ignore (→ .cvsignore)
                                      r  revert (→ Server-Version)
                                      d  preview diff
                                     Esc back (keep selection)
```

**Phase 3 — Filterung + Ausführung**:

Wenn man eine Aktion wählt, filtert der Staging-Tab automatisch auf
passende Dateien. Nicht passende werden ausgegraut aber bleiben in der
Liste (man sieht warum sie rausgefiltert wurden):

Beispiel: User drückt `c` (Commit):

```
 Staged — commit (2 of 4 files)    Message:
 reports/                 ┌──────────────────────────────┐
   [x] M  report2026.tex           │ add pages field             │
   [x] C  report-lit.bib           └──────────────────────────────┘
   --- ?  .DS_Store      (skip: not tracked)
 meetings/                [Enter]   commit
   [x] M  minutes-2026-04.tex      [Ctrl+E]  edit in $EDITOR
                                    [Space]   deselect file
                                    [Esc]     back to action list
```

Die `?`-Datei wird übersprungen mit dem Grund ("not tracked").
Man kann noch einzelne Dateien mit `Space` deselektieren.
`Enter` führt den Commit aus.

Beispiel: User drückt `a` (Add):

```
 Staged — add (1 of 4 files)
 reports/
   --- M  report2026.tex   (skip: already tracked)
   --- C  report-lit.bib   (skip: already tracked)
   [x] ?  .DS_Store
 meetings/
   --- M  minutes-2026-04  (skip: already tracked)

 [Enter] cvs add    [Space] deselect    [Esc] back
```

Beispiel: User drückt `U` (Force Update):

```
 Staged — force update (2 of 4 files)
 reports/
   [x] M  report2026.tex    ⚠ lokale Änderungen werden überschrieben
   --- C  report-lit.bib     (skip: conflict — resolve first)
   --- ?  .DS_Store          (skip: not tracked)
 meetings/
   [x] M  minutes-2026-04   ⚠ lokale Änderungen werden überschrieben

 [Enter] force update (with backup)    [Esc] back
```

**Filterregeln pro Aktion**:

| Aktion       | Erlaubte Status | Skip-Grund für andere                  |
|--------------|-----------------|----------------------------------------|
| `c` commit   | M, C (resolved) | "not tracked", "conflict unresolved"   |
| `u` update   | alle            | (keine Filterung)                      |
| `U` force    | M               | "not tracked", "resolve first"         |
| `a` add      | ?               | "already tracked"                      |
| `D` delete   | M, (leer)       | "not tracked"                          |
| `i` ignore   | ?               | "already tracked"                      |
| `r` revert   | M               | "not tracked", "no changes"            |

**Commit-Message-Eingabe** (nur bei Aktion `c`):

**Inline** (default): Einzeiliges Textfeld. `Tab` wechselt
den Fokus zwischen Dateiliste und Message-Feld. `Enter` committet.

**$EDITOR** (für mehrzeilige Messages): `Ctrl+E` öffnet den konfigurierten
Editor mit einer temporären Datei:

```
# Commit message for lazycvs
# Files to commit:
#   M  reports/report2026.tex
#   C  reports/report-lit.bib
#   M  meetings/minutes-2026-04.tex
#
# Lines starting with '#' are ignored.
```

```go
func (m *StagedModel) openEditorForMessage() tea.Cmd {
    tmpFile, _ := os.CreateTemp("", "lazycvs-commit-*.txt")
    fmt.Fprintln(tmpFile, "")
    fmt.Fprintln(tmpFile, "# Commit message for lazycvs")
    fmt.Fprintln(tmpFile, "# Files to commit:")
    for _, f := range m.filtered {
        fmt.Fprintf(tmpFile, "#   %s  %s\n", f.Status, f.Path)
    }
    fmt.Fprintln(tmpFile, "#")
    fmt.Fprintln(tmpFile, "# Lines starting with '#' are ignored.")
    tmpFile.Close()

    editor := os.Getenv("EDITOR")
    if editor == "" { editor = "vim" }
    c := exec.Command(editor, tmpFile.Name())

    return tea.ExecProcess(c, func(err error) tea.Msg {
        content, _ := os.ReadFile(tmpFile.Name())
        os.Remove(tmpFile.Name())
        var lines []string
        for _, line := range strings.Split(string(content), "\n") {
            if !strings.HasPrefix(line, "#") {
                lines = append(lines, line)
            }
        }
        msg := strings.TrimSpace(strings.Join(lines, "\n"))
        return editorMessageMsg{message: msg, err: err}
    })
}
```

**Keybindings im Staging-Tab**:

Phase 2 (Aktion wählen):

| Taste    | Aktion                                         |
|----------|------------------------------------------------|
| `j`/`k`  | Durch selektierte Dateien navigieren           |
| `Space`  | Datei deselektieren                            |
| `c`      | → Commit (filtert auf M/C)                     |
| `u`      | → Update (alle Dateien)                        |
| `U`      | → Force Update (filtert auf M, mit Warnung)    |
| `a`      | → Add (filtert auf ?)                          |
| `D`      | → Delete (cvs remove)                          |
| `i`      | → Ignore (filtert auf ?)                       |
| `r`      | → Revert (filtert auf M, mit Backup)           |
| `d`      | Diff der fokussierten Datei (→ Tab 5)          |
| `Esc`    | Zurück zu Tab 1 (Selektion bleibt)             |

Phase 3 (nach Aktionswahl):

| Taste    | Aktion                                         |
|----------|------------------------------------------------|
| `j`/`k`  | Durch gefilterte Dateien navigieren            |
| `Space`  | Datei aus Aktion deselektieren                 |
| `Enter`  | Aktion ausführen                               |
| `Ctrl+E` | Message in $EDITOR (nur bei Commit)            |
| `Tab`    | Fokus: Dateiliste ↔ Message (nur bei Commit)   |
| `Esc`    | Zurück zu Phase 2 (Aktionswahl)                |

**Nach der Aktion**: Console zeigt die CVS-Kommandos + Ergebnis.
Erfolgreich bearbeitete Dateien werden aus der Selektion entfernt.
Der User kann mit `1` zurück zum Tree.

**Leerer Staging-Tab**:

```
 Staged (0 files)

 Keine Dateien selektiert.

 Gehe zu [1] Tree oder [2] Favorites
 und selektiere Dateien mit Space.
```

### Tab 4 — History

Linke Spalte zeigt die Revisionsliste einer Datei, rechte Spalte den
Inhalt oder Diff der ausgewählten Revision.

```go
type HistoryModel struct {
    path       string
    revisions  []Revision
    cursor     int
    mode       HistoryMode  // Content, Diff, Blame
    content    string       // aktueller Content/Diff/Blame
    rev1       string       // für freien Vergleich
    rev2       string
}

type HistoryMode int
const (
    HistoryContent HistoryMode = iota
    HistoryDiff
    HistoryBlame
)
```

**Darstellung**:

```
 revisions — report-lit.bib        content [d:diff] [b:blame] [f:free compare]
 1.8  alice   Apr 23  HEAD         1  @article{smith2017,
 1.7  bob Apr 20  ────         2    author = {Author Name},
 1.6  carol   Mar 15               3    title  = {Computational...},
 1.5  alice   Feb 28               4    journal = {ACL},
 1.4  bob Jan 10               5    year   = {2017},
 1.3  carol   Nov 22               6    pages  = {176--187}
 1.2  alice   Sep 03               7  }
 1.1  carol   Jul 15               8
                                    9  @inproceedings{jones2025,
```

**Keybindings**:
- `j`/`k`: Durch Revisionen navigieren (Content rechts aktualisiert sich)
- `Enter` oder `c`: Content-Modus (Dateiinhalt dieser Revision)
- `d`: Diff-Modus (Diff zur vorherigen Revision)
- `b`: Blame-Modus (Revision + Autor pro Zeile)
- `w`: Compare-Modus (Revision vs. aktuelle Working Copy)
- `f`: Freier Vergleich (zwei Revisionen via Dialog auswählen)
- `e`: Aktuelle Revision in $EDITOR öffnen

**Einstieg**: Von Tab 1 oder 2 mit `h` auf einer Datei → springt zu Tab 4
mit dieser Datei geladen.

### Tab 5 — Diff

Zeigt den Diff einer Datei als Inline-Ansicht im Terminal. Für echtes
Editieren springt man in den externen Editor.

```go
type DiffModel struct {
    path     string
    hunks    []DiffHunk
    mode     DiffMode    // Unified, SideBySide
    viewport viewport.Model  // Bubble Tea Viewport für Scrolling
}
```

**Darstellung (Unified)**:

```
 diff — report-lit.bib (1.7 → local)
   @@ -4,3 +4,4 @@
     journal   = {ACL},
 -   year      = {2017}
 +   year      = {2017},
 +   pages     = {176--187}
   }
```

**Darstellung (Side-by-Side)** — wenn das Terminal breit genug ist (>120 Spalten):

```
 diff — report-lit.bib
 1.7 (server)                      │ local
 ─────────────────────────────────│──────────────────────────────────
   journal   = {ACL},              │   journal   = {ACL},
 - year      = {2017}              │ + year      = {2017},
                                   │ + pages     = {176--187}
   }                               │   }
```

**Keybindings**:
- `j`/`k`: Scrollen
- `s`: Zwischen Unified und Side-by-Side wechseln
- `e`: In $EDITOR öffnen (`code --diff`, `emacsclient ediff`, etc.)
- `q` oder `Esc`: Zurück zum vorherigen Tab

**Einstieg**: Von Tab 1 oder 2 mit `d` auf einer Datei → springt zu Tab 4.

---

## 5. Keybindings

### Globale Bindings (funktionieren in allen Tabs)

| Taste         | Aktion                                    |
|---------------|-------------------------------------------|
| `1`-`5`       | Tab wechseln                              |
| `Tab`         | Nächster Tab                              |
| `Shift+Tab`   | Vorheriger Tab                            |
| `[` / `]`     | Fokus: linke / rechte Spalte              |
| `Ctrl+J`      | Fokus: Console                            |
| `q`           | Beenden (mit Bestätigung wenn uncommitted) |
| `?`           | Hilfe-Overlay anzeigen                    |

### Datei-Aktionen (wenn eine Datei in der rechten Spalte fokussiert ist)

| Taste    | Aktion                                         |
|----------|------------------------------------------------|
| `d`      | Diff anzeigen (→ Tab 5)                        |
| `c`      | Zum Staging-Tab (→ Tab 3) — Aktion wählen      |
| `u`      | Update: `cvs update` auf Datei/Verzeichnis     |
| `U`      | Force Update: `cvs update -C` (mit Bestätigung)|
| `r`      | Revert (mit Backup + Bestätigung)              |
| `h`      | History anzeigen (→ Tab 4)                     |
| `e`      | In $EDITOR öffnen                              |
| `E`      | In externem Diff-Tool öffnen                   |
| `o`      | In OS öffnen (Finder/Nautilus)                 |
| `a`      | `cvs add` (bei ?-Dateien)                      |
| `i`      | Ignore-Dialog (bei ?-Dateien)                  |
| `p`      | Content-Vorschau als Overlay (Dialog)          |
| `v`      | Layout-Variante wechseln (Dirs+Files ↔ TreeViewDetails) |
| `F`      | Dateiliste filtern: zyklisch (All → M → C → ? → All) |
| `Space`  | Datei selektieren/deselektieren                |
| `Enter`  | Datei-Details / Unterverzeichnis aufklappen    |
| `f`      | Rechte Spalte: Flat-Ansicht                    |
| `s`      | Rechte Spalte: Sub-Ansicht (gruppiert)         |
| `t`      | Rechte Spalte: Tree-Ansicht (aufklappbar)      |

**Direkte Aktionen vs. Staging-Tab**:

`u`, `U`, `r`, `a`, `i` funktionieren direkt auf der fokussierten Datei —
kein Umweg über den Staging-Tab nötig. `c` wechselt zum Staging-Tab weil
ein Commit eine Message braucht und man die Dateiauswahl überprüfen will.

Für Bulk-Aktionen (mehrere Dateien gleichzeitig updaten, adden, etc.)
selektiert man mit `Space` und geht dann über den Staging-Tab (Tab 3).

**Update-Ergebnis-Handling**:

`u` (Update) kann drei Ergebnisse haben. Der TUI prüft nach jedem Update
den Status und reagiert:

```
 u auf Datei/Verzeichnis
   │
   ├─ Sauberer Merge
   │    → Console: "ok" (grün)
   │    → Status verschwindet, Dateiliste refresht
   │
   ├─ Konflikt (C)
   │    → Console: "C path/to/file" (rot)
   │    → Status wechselt zu C (rot) in Dateiliste
   │    → Keybar zeigt Hinweis: "Conflict — press e to edit"
   │
   └─ "Move away" (Datei im Weg)
       → Console: "move away path/to/file; it is in the way" (rot)
       → Dialog:
         ┌─ File in the way ──────────────────────────┐
         │                                            │
         │  path/to/file existiert lokal und          │
         │  blockiert das Update.                     │
         │                                            │
         │  [m] Move aside (→ file.moved-by-lazycvs)   │
         │  [d] Delete local file                     │
         │  [k] Keep local, skip update               │
         │  [e] Edit in $EDITOR                       │
         │                                            │
         │  [Esc] cancel                              │
         └────────────────────────────────────────────┘
```

`U` (Force Update) erzeugt keine Konflikte — es überschreibt immer die
lokale Version. Vor dem Überschreiben wird ein `.lazycvs-backup` erstellt.
Nach dem Force Update zeigt der TUI:

```
 Console:
 08:45:20  $ cvs update -C report.tex
 08:45:21  U report.tex
 08:45:21  ok — backup: report.tex.lazycvs-backup
           [z] undo (restore backup)
```

Die `z`-Taste (Undo) erscheint temporär in der Keybar und stellt das
Backup wieder her.

### Tree-spezifische Bindings (Tab 1, linke Spalte)

| Taste    | Aktion                                         |
|----------|------------------------------------------------|
| `j`/`k`  | Hoch/Runter navigieren                         |
| `h`/`l`  | Verzeichnis zuklappen / aufklappen             |
| `Enter`  | Verzeichnis aufklappen + Dateien rechts laden  |
| `gg`/`G` | Anfang / Ende                                  |
| `/`      | Fuzzy-Suche starten                            |
| `Space`  | Alle geänderten Dateien im Verzeichnis selektieren |
| `+`      | Verzeichnis als Favorit hinzufügen             |

### Console-Bindings (wenn Console fokussiert)

| Taste    | Aktion                                         |
|----------|------------------------------------------------|
| `j`/`k`  | Durch Console-Einträge scrollen                |
| `y`      | Gesamten Output kopieren                       |
| `x`      | Console leeren                                 |

---

## 6. Dialoge

Modale Dialoge erscheinen zentriert über dem Hauptlayout. Der Hintergrund
wird gedimmt. Escape schließt den Dialog.

### Commit

Commits werden über den Staging-Tab (Tab 3) abgewickelt, nicht über einen
modalen Dialog. Ablauf:

1. In Tab 1 oder 2 Dateien mit `Space` selektieren
2. `c` oder `3` wechselt zu Tab 3 (Staged)
3. Dort: Auswahl überprüfen, Message eingeben, `Enter` committet
4. Für mehrzeilige Messages: `Ctrl+E` öffnet $EDITOR

Siehe Tab 3 für Details.

### Force-Update-Dialog

```
┌─ Force Update ───────────────────────────────────┐
│                                                  │
│  Force update report2026.tex?           │
│                                                  │
│  ⚠ Lokale Änderungen werden überschrieben.       │
│  Backup: report2026.tex.lazycvs-backup   │
│                                                  │
│  [y: force update]  [n: cancel]                  │
└──────────────────────────────────────────────────┘
```

### Content-Vorschau (Taste `p`)

Zeigt den Dateiinhalt als Overlay-Dialog. Nützlich um schnell in eine
Datei zu schauen ohne sie in $EDITOR zu öffnen:

```
┌─ Preview — report-lit.bib ──────────────┐
│  1  @article{smith2017,                      │
│  2    author = {Author Name},               │
│  3    title  = {Computational Argumentation},     │
│  4    journal = {ACL},                            │
│  5    year   = {2017},                            │
│  6    pages  = {176--187}                         │
│  7  }                                            │
│  8                                                │
│  [j/k: scroll]  [e: edit in $EDITOR]  [Esc: close]│
└──────────────────────────────────────────────────┘
```

### Revert-Dialog

```
┌─ Revert ─────────────────────────────────────────┐
│                                                  │
│  Revert report2026.tex?                 │
│                                                  │
│  Lokale Änderungen werden überschrieben.         │
│  Backup: report2026.tex.lazycvs-backup   │
│                                                  │
│  [y: revert]  [n: cancel]                        │
└──────────────────────────────────────────────────┘
```

### Ignore-Dialog

```
┌─ Ignore ─────────────────────────────────────────┐
│                                                  │
│  Ignore .DS_Store:                               │
│                                                  │
│  [1] Nur diese Datei (.cvsignore lokal)          │
│  [2] Alle *.DS_Store (global ~/.cvsignore)       │
│  [3] ".DS_Store" überall (global)                │
│  [4] LaTeX-Preset hinzufügen                     │
│                                                  │
│  [1-4: wählen]  [Esc: cancel]                    │
└──────────────────────────────────────────────────┘
```

### Conflict-Dialog

```
┌─ Conflict — report-lit.bib ─────────────┐
│                                                   │
│  Region 1 of 1:                                   │
│                                                   │
│  LOCAL (yours):                                   │
│    pages = {176--187}                             │
│                                                   │
│  SERVER (theirs):                                 │
│    year = {2017}                                  │
│                                                   │
│  [l: keep local]  [s: keep server]  [e: edit in $EDITOR] │
└───────────────────────────────────────────────────┘
```

Bei `e` wird die Datei in $EDITOR geöffnet. Der User löst den Konflikt
manuell (entfernt die Marker), speichert, und kehrt zum TUI zurück.

### Fuzzy-Suche

```
┌─ Search ─────────────────────────────────────────┐
│  > dialok                                        │
│                                                  │
│    project-alpha/reports/ │
│    project-alpha/meetings/│
│    report2026.tex                       │
│    report-lit.bib                       │
│    report2025.tex                       │
│                                                  │
│  [Enter: go to]  [Esc: cancel]                   │
└──────────────────────────────────────────────────┘
```

Die Suche nutzt Fuzzy-Matching (`sahilm/fuzzy` Library). Optional kann
sie extern an `fd` oder `rg` delegiert werden für schnellere Ergebnisse
in großen Repositories:

```go
func (m *SearchModel) search(query string) []string {
    if m.useFd {
        // fd --type f --color never <query> im Working Directory
        out, _ := exec.Command("fd", "--type", "f", query).Output()
        return strings.Split(string(out), "\n")
    }
    // Fallback: interne Fuzzy-Suche über den Tree
    return fuzzy.Find(query, m.allPaths)
}
```

---

## 7. Console

Die Console ist ein persistentes Panel am unteren Rand das in allen Tabs
sichtbar ist. Es zeigt die letzten CVS-Kommandos mit Output.

```go
type ConsoleModel struct {
    entries  []ConsoleEntry
    viewport viewport.Model
    height   int  // default: 6 Zeilen, resizable
}

type ConsoleEntry struct {
    Timestamp time.Time
    Command   string
    Stdout    []string
    Stderr    []string
    Duration  time.Duration
    Success   bool
}
```

**Darstellung**:

```
 console
 08:45:12  $ cvs -q update -d -P
 08:45:14  M reports/report2026.tex
 08:45:14  C reports/report-lit.bib        ← rot
 08:45:15  cvs update: cannot open directory .../legacy-...    ← gelb
 08:45:18  ok (took 6.2s)                                    ← grün
```

**Farbcodierung**: Kommandos grün, stdout weiß, stderr rot, Warnungen gelb,
Status-Zeile grün (ok) oder rot (FEHLER).

**Console-Filter**: Zyklisch umschaltbar mit einer Taste:
- **All** — alle Einträge anzeigen
- **Errors** — nur fehlerhafte Kommandos
- **Slow** — nur Kommandos die länger als 5s dauerten

**Resize**: `Ctrl+K` vergrößert die Console (mehr Zeilen), `Ctrl+Shift+K`
verkleinert sie. Minimum: 3 Zeilen, Maximum: halbe Terminalhöhe.

**Maus-Support**: Klick auf ein Panel fokussiert es, Scrollrad scrollt
in der fokussierten Liste/Console.

---

## 8. Editor-Integration

Der TUI ist bewusst kein Editor. Für alles was Editieren erfordert —
Conflict Resolution, Diff-Bearbeitung, mehrzeilige Commit-Messages —
springt der TUI in den konfigurierten externen Editor.

### Ablauf

```
TUI → Suspend (Ctrl+Z-ähnlich) → Editor startet → User editiert → 
Editor schließt → TUI resumed → Status aktualisiert
```

In Bubble Tea:

```go
func openInEditor(path string) tea.Cmd {
    editor := os.Getenv("EDITOR")
    if editor == "" { editor = "vim" }
    c := exec.Command(editor, path)
    return tea.ExecProcess(c, func(err error) tea.Msg {
        return editorClosedMsg{path: path, err: err}
    })
}
```

`tea.ExecProcess` suspendiert den TUI, übergibt das Terminal an den
Editor-Prozess, und resumed den TUI wenn der Editor schließt. Das
funktioniert mit vim, emacs (-nw), nano, und allen anderen Terminal-Editoren.

### Externer Diff-Editor

Für Side-by-Side Diff-Bearbeitung (z.B. bei Conflicts) wird der
konfigurierte Diff-Editor gestartet:

```go
var diffToolPresets = map[string]string{
    "vscode":   `code --wait --diff "$LOCAL" "$SERVER"`,
    "emacs":    `emacsclient --eval '(ediff-files "$LOCAL" "$SERVER")'`,
    "vimdiff":  `vimdiff "$LOCAL" "$SERVER"`,
    "meld":     `meld "$LOCAL" "$SERVER"`,
    "opendiff": `opendiff "$LOCAL" "$SERVER"`,
    "kdiff3":   `kdiff3 "$LOCAL" "$SERVER"`,
}
```

Taste `E` (Großbuchstabe) öffnet den externen Diff-Editor, `e` (klein)
öffnet die Datei normal in $EDITOR.

---

## 9. CVS-Command-Layer

Der CVS-Layer in `cvs/` ist eine pure Datenschicht: jede Funktion nimmt
String-Input (CVS-Stdout) und liefert Go-Structs. Kein Rendering, kein
HTML/JSON, keine UI-Annahmen.

- **Executor** (`executor.go`): `sync.Mutex` serialisiert alle CVS-Aufrufe,
  `context.WithTimeout` deckelt langsame Befehle, jeder Run wird ans
  `CommandLog` weitergegeben
- **ValidatePath**: `filepath.EvalSymlinks` schützt gegen Symlink-Ausbrüche
  aus dem Working-Copy
- **CommandLog** (`commandlog.go`): Ringbuffer (50 Einträge), zählt
  ungelesene Errors für den ⚠-Indikator in der Tab-Bar
- **Informational Exits**: `cvs diff` / `cvs status` / `cvs log` /
  `cvs update -n` exiten 1 wenn sie "Hier sind die Daten, mit Hinweis"
  meinen — der Executor markiert die als Success, damit der ⚠-Counter
  nur echte Fehler zählt
- **Error-Patterns**: Lock, Auth, Network, Stale, "move away"

### Large-Repo Heuristic

Für große Repositories (wie `working-projects` mit hunderten
Verzeichnissen) ist ein vollständiger rekursiver `cvs update -n`
beim Start zu langsam. Die TUI verwendet eine Heuristik:

```go
func countFilesQuick(dir string) int {
    // Schneller Dateizähler ohne CVS
    count := 0
    filepath.WalkDir(dir, func(path string, d fs.DirEntry, err error) error {
        if d.Name() == "CVS" { return filepath.SkipDir }
        if !d.IsDir() { count++ }
        if count > 1000 { return filepath.SkipAll }
        return nil
    })
    return count
}
```

Bei mehr als 1000 Dateien wird der initiale Status lazy pro Verzeichnis
geladen statt rekursiv. Verzeichnis-Status-Counts werden asynchron
nachgeladen wenn man ein Verzeichnis aufklappt.

### Asynchrones Message-Passing

Die TUI nutzt Bubble Tea's Message-System für nicht-blockierende
CVS-Operationen:

| Message              | Auslöser                    | Wirkung                    |
|----------------------|-----------------------------|----------------------------|
| `previewMsg`         | Datei in Baum fokussiert    | Diff-Vorschau rechts laden |
| `dirStatusMsg`       | Verzeichnis aufgeklappt     | Status-Counts laden        |
| `stagedStatusMsg`    | Tab 3 geöffnet              | Staging-Status refreshen   |
| `treeDirLoadedMsg`   | Lazy-Load eines Verzeichnisses | Baum-Knoten einfügen    |

Alle CVS-Kommandos laufen als `tea.Cmd` und liefern Ergebnisse als
Messages zurück — die TUI bleibt responsiv während CVS arbeitet.

---

## 10. Konfiguration

### Config-Datei

Pfad: `~/.config/lazycvs/config.toml`

```toml
# lazycvs TUI Konfiguration

[cvs]
binary = "cvs"
default_flags = ["-q"]
timeout = 60

[favorites]
[[favorites.dirs]]
name = "Project Alpha — Reports"
path = "project-alpha/reports"
color = "blue"

[[favorites.dirs]]
name = "Project Alpha — Meetings"
path = "project-alpha/meetings"

[[favorites.dirs]]
name = "Project Beta — Notes"
path = "project-beta/notes"
color = "teal"

[ignore]
global_patterns = [
  ".DS_Store", "._*",
  "*.swp", "*.swo", "*~",
  "*.aux", "*.log", "*.synctex.gz", "*.toc", "*.bbl", "*.blg",
  "*.out", "*.fdb_latexmk", "*.fls", "*.bcf", "*.run.xml",
]
sync_cvsignore = true

[editor]
diff_tool = "vimdiff"
# diff_tool = "vscode"
# diff_tool = "emacs"

[search]
use_fd = false       # true: nutze fd für Dateisuche statt internes Fuzzy
use_rg = false       # true: nutze rg für Textsuche

[ui]
console_height = 6   # Zeilen für Console-Panel
tree_width = 30      # Spaltenbreite für Tree-Panel (Prozent oder Zeichen)
```

Kein `[server]`-Block — kein HTTP-Server nötig.

---

## 11. CLI-Interface

### Start

```bash
# TUI im aktuellen Verzeichnis (default)
lazycvs

# Bestimmtes Unterverzeichnis — Baum öffnet sich dort
lazycvs another-checkout/bin

# Bestimmte Datei — Baum öffnet sich im Elternverzeichnis
lazycvs another-checkout/bin/note.txt

# Voller Pfad — startet im angegebenen Verzeichnis (muss ein CVS-WC sein)
lazycvs /path/to/cvs-wc/some/deep/subdir

# Direkt auf dem Server via SSH
ssh cvs.example.com
cd /home/user/working-projects
lazycvs
```

Wenn das aktuelle Verzeichnis kein CVS-WC ist (kein `CVS/Root`-File), greift
der `[cvs] default_path` aus der Config als Fallback — praktisch wenn man
lazycvs aus einem beliebigen Terminal startet ohne erst ins WC zu cd'en.

### Flags

| Flag       | Default     | Beschreibung                                |
|------------|-------------|---------------------------------------------|
| `-cvs`     | `cvs`       | Pfad zum CVS-Binary (sonst aus `$PATH`)     |
| `-config`  | (auto)      | Pfad zur Config-Datei                       |
| Argument   | `.`         | Pfad zur Working Copy oder Subdirectory     |

Die TUI ist das einzige Frontend — kein separater Web-Modus.

### Startup-Validierung

Beim Start prüft `lazycvs`:
1. Ist `cvs` installiert und erreichbar?
2. Ist das angegebene Verzeichnis eine CVS Working Copy? (`CVS/Root` vorhanden?)
3. Existiert eine Config-Datei? Falls nicht → Defaults verwenden
4. Ist das Terminal groß genug? (Minimum: 80x24)

---

## 12. Farbschema

Lip Gloss Styles, angepasst an Standard-Terminal-Farbpaletten. Funktioniert
in Light und Dark Terminals.

```go
var (
    colorModified  = lipgloss.Color("4")   // Blau (ANSI)
    colorConflict  = lipgloss.Color("1")   // Rot
    colorUpdated   = lipgloss.Color("2")   // Grün
    colorUntracked = lipgloss.Color("8")   // Grau
    colorStale     = lipgloss.Color("3")   // Gelb
    colorServer    = lipgloss.Color("8")   // Grau (nur auf Server)
    colorBorder    = lipgloss.Color("8")   // Grau
    colorActive    = lipgloss.Color("4")   // Blau (aktiver Tab/Panel)
)
```

ANSI-Farben statt Hex-Werte — funktioniert in jedem Terminal und respektiert
das Farbschema des Users (Solarized, Dracula, Catppuccin, etc.).

---

## 13. Build & Distribution

### Makefile

```makefile
BINARY=lazycvs
VERSION=$(shell git describe --tags --always)

build:
	go build -ldflags "-s -w -X main.version=$(VERSION)" -o $(BINARY) .

release:
	GOOS=linux   GOARCH=amd64 go build -o $(BINARY)-linux-amd64 .
	GOOS=darwin  GOARCH=amd64 go build -o $(BINARY)-darwin-amd64 .
	GOOS=darwin  GOARCH=arm64 go build -o $(BINARY)-darwin-arm64 .
	GOOS=windows GOARCH=amd64 go build -o $(BINARY)-windows-amd64.exe .
```

### Erwartete Binary-Größe

~8-10 MB (Go Binary mit Bubble Tea + Lip Gloss + Bubbles, ohne Debug-Symbole).
Etwas größer als die Web-Version (~5-7 MB) wegen der TUI-Libraries, aber
immer noch eine einzelne Datei ohne externe Dependencies.

### Dependencies

| Dependency                | Zweck                              |
|---------------------------|------------------------------------|
| `charmbracelet/bubbletea` | TUI Framework (Elm-Pattern)        |
| `charmbracelet/bubbles`   | Fertige Widgets (List, Viewport)   |
| `charmbracelet/lipgloss`  | Terminal-Styling                   |
| `charmbracelet/x/ansi`    | ANSI-aware String-Truncation       |
| `BurntSushi/toml`         | Config-Datei                       |
| `sahilm/fuzzy`            | Fuzzy-Matching für Suche (20 Ergebnisse max) |

### Voraussetzungen

- `cvs` muss installiert sein
- Netzwerkzugang zum CVS-Server
- Terminal mit mindestens 80x24 Zeichen
- Optional: `fd` und/oder `rg` für schnellere Suche

---

## 14. Abgrenzung

### Was lazycvs TUI NICHT ist

- Kein Editor (dafür gibt es $EDITOR, emacs, vim, VS Code)
- Kein vollständiger Diff-Editor (dafür gibt es vimdiff, ediff, meld)
- Kein CVS-Server-Ersatz
- Kein Migration-Tool (kein CVS-to-Git)

### Was lazycvs TUI besser macht als die Web-Version

- Kein Browser nötig
- Funktioniert über SSH ohne Port-Forwarding
- Sofortige Reaktion (kein HTTP-Overhead)
- Nahtlose $EDITOR-Integration
- Respektiert das Terminal-Farbschema des Users

### Was die Web-Version besser macht

- Visuell reichhaltiger (Side-by-Side Diff als HTML-Tabelle)
- JSON-API für Scripts und CI/CD
- Niedrigerer Einstieg für Eclipse-Umsteiger

---

## 15. Implementierungsstand

### Gebaut (über die Spec hinaus)

| Feature                   | Beschreibung                                  |
|---------------------------|-----------------------------------------------|
| TreeViewDetails (Var. B)  | Voller Baum + Diff-Vorschau, Taste `v`        |
| Large-Repo Heuristic      | 1000-Datei-Schwelle für Lazy-Loading           |
| Content-Vorschau (`p`)    | Dateiinhalt als Overlay-Dialog                |
| Force-Update-Dialog       | Eigener Dialog-Typ mit Backup-Hinweis         |
| Console-Filter            | Zyklisch: All / Errors / Slow                 |
| History `w` Taste         | Compare vs. Working Copy                      |
| Dateiliste-Filter `F`     | Zyklisch nach Status (All → M → C → ? → All) |
| Maus-Support              | Klick-to-Focus, Scrollrad                     |
| ANSI-aware Truncation     | Via `charmbracelet/x/ansi.Truncate`           |
| Async Message-Flow        | Lazy-Loading via Bubble Tea Messages          |
| CVS diff Exit-Code        | Exit 1 = Unterschiede vorhanden, kein Fehler  |

### Gebaut aber ungenutzt

| Feature                | Status                                         |
|------------------------|------------------------------------------------|
| `EditorConfig.DiffCommand` | Feld existiert, nur `DiffTool` wird gelesen |
| `[ui] tree_width`      | In Config definiert, TUI liest es nicht        |
| `[ui] console_height`  | In Config definiert, TUI hardcoded auf 6       |

### Spec → nicht gebaut (bewusst)

| Feature                   | Grund                                         |
|---------------------------|-----------------------------------------------|
| Side-by-Side Diff im TUI  | `BuildSideBySide` existiert, TUI nutzt nur Unified |
| Hunk-basierte Conflict-Merge | Nur Local/Server, kein Per-Hunk               |
| Ignore-Presets im TUI      | Presets in Config, TUI-Dialog hat keinen Selector |
| Breadcrumb-Navigation     | Nicht implementiert                            |