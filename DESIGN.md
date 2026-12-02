# Stretch24 - Design-System

Alle Design-Entscheide leben als CSS-Custom-Properties in
`assets/style.css` (`:root`). Dieses Dokument erklärt, was es gibt und wann
man was nimmt. Regel: **kein neuer Wert ohne Token.** Wer einen Abstand,
eine Schriftgrösse oder einen Radius braucht, nimmt die nächstliegende
Stufe, statt einen Zwischenwert zu erfinden.

Sprache: Deutsch, konsistent mit `CLAUDE.md` und den Code-Kommentaren
(das README ist Englisch, weil es das öffentliche Aushängeschild ist).

## Farben

Die Palette ist an die von [upnext](https://xenofex7.github.io/upnext/)
angeglichen: Indigo, Violett und Pink auf tiefem Indigo-Schwarz.

| Token | Light | Dark | Verwendung |
| --- | --- | --- | --- |
| `--accent` | `#4f46e5` | `#818cf8` | Primärflächen, aktive Zustände |
| `--accent-soft` | `#4f46e51f` | `#818cf82e` | Hinterlegte Pillen und Markierungen |
| `--accent-strong` | `#4338ca` | `#c4b5fd` | Akzent-Text, Fokus-Ring, Fortschritt |
| `--accent-ink` | `#ffffff` | `#14112b` | Text **auf** Akzentflächen |
| `--danger` | `#e11d48` | `#fb7185` | Löschen-Aktionen |
| `--bg` | `#f7f7fb` | `#0c0a1d` | Seitenhintergrund |
| `--surface` | `#ffffff` | `#15122e` | Karten, Dialoge, Felder |
| `--text` | `#171433` | `#eeedf8` | Fliesstext |
| `--muted` | `#5b5880` | `#a6a3c7` | Sekundärtext |
| `--border` | `#e4e2f2` | `#2a2648` | Trennlinien, Kartenrand |
| `--border-strong` | `#8b88ad` | `#6e6a99` | Formularfeld-Rahmen (mind. 3:1) |

Dazu zwei Verläufe und ein Schein, die den upnext-Look tragen:

| Token | Verwendung |
| --- | --- |
| `--gradient` | Akzent-Text (Indigo zu Violett zu Pink), via `background-clip: text` |
| `--gradient-soft` | Icon-Flächen: Routinen-Icon, Abschluss-Icon |
| `--glow` | Farbiger Schein unter Logo und Primär-Button |

Kontrast-Regeln, die nicht verhandelbar sind:

- Text auf Akzentflächen ist **immer** `--accent-ink`. Welche Hälfte das
  ist, hängt am Theme: Weiss auf `#4f46e5` (6.3:1), dunkles Indigo auf
  `#818cf8` (6.3:1). Ein fester Wert für beide Themes geht hier nicht.
- Bedienelement-Rahmen und Fortschrittsanzeigen brauchen 3:1 gegen ihre
  Fläche, deshalb `--border-strong` bzw. `--accent-strong`.
- Verlaufs-Text (`.accent`) ist dekorativ und steht nie allein: im Hero
  trägt `Stretch` in `--text` die Aussage, `24` ist der Akzent.
- Neue Farbwerte kommen als Token dazu, immer als `light-dark()`-Paar.
  Direkte Hex-Werte in Regeln sind ein Fehler (Ausnahme: der
  Dialog-Backdrop, der in beiden Themes gleich dunkel sein soll).

Jeder Farbwert steht als `light-dark(hell, dunkel)` genau einmal in
`:root`, es gibt keinen zweiten Token-Block für Dark. Welche Hälfte gilt,
entscheidet `color-scheme` - und damit ziehen auch Scrollbars und
Formular-Chrome automatisch mit.

Voreingestellt ist `color-scheme: light dark`, also die System-Einstellung.
Die Auswahl "Erscheinungsbild" im Footer setzt `data-theme="light"` bzw.
`"dark"` auf `<html>` und nagelt `color-scheme` damit fest; `app.js` zieht
zusätzlich die `theme-color`-Metas nach, damit die installierte App die
passende Statusleiste bekommt.

## Abstände

4-px-Raster. Die Zahl im Namen ist der Faktor: `--space-3` = 3 × 4 px = 12 px.

| Token | Wert | Typisch für |
| --- | --- | --- |
| `--space-1` | 4 px | Pillen-Innenabstand, Mikro-Abstände |
| `--space-2` | 8 px | Icon-zu-Text, kleine Innenabstände |
| `--space-3` | 12 px | Raster-Gaps, Feld-Innenabstand |
| `--space-4` | 16 px | Standard-Abstand zwischen Elementen |
| `--space-5` | 20 px | Seiten-Innenabstand (Sections, Builder) |
| `--space-6` | 24 px | Dialog-Innenabstand, grössere Blöcke |
| `--space-8` | 32 px | Sektions-Abstand |
| `--space-12` | 48 px | Hero oben, Footer unten |

## Typografie

Ein Font-Stack (`-apple-system` vor `system-ui`, wie bei upnext), keine
Webfonts. Zeilenhöhe 1.6 im Fliesstext, 1.2 in Überschriften, überall
`letter-spacing: -0.02em` auf Überschriften. `h1` ist 800, `h2` 750.

| Token | Wert | Verwendung |
| --- | --- | --- |
| `--text-xs` | 0.8 rem | Pillen, Kategorien, Zähler |
| `--text-sm` | 0.875 rem | Sekundärtext, Karten-Beschreibung, Footer |
| `--text-base` | 1 rem | Fliesstext (Body-Default) |
| `--text-md` | 1.125 rem | Kartentitel, Tagline |
| `--text-lg` | 1.375 rem | Sektions- und Dialog-Überschriften |
| `--text-xl` | 1.5 rem | Player-Titel, Countdown |
| `--text-2xl` | 2 rem | Abschluss-Screen |
| `--text-hero` | `clamp(2rem, 6vw, 3rem)` | Nur der Hero-Titel |

Kleiner als `--text-xs` wird nichts gesetzt. Wenn etwas kleiner wirken
soll, ist es meist eine Frage von Farbe (`--muted`) oder Gewicht.

## Radien

| Token | Wert | Verwendung |
| --- | --- | --- |
| `--radius-xs` | 4 px | Fortschrittssegmente |
| `--radius-sm` | 8 px | Kleine Icon-Buttons |
| `--radius-md` | 12 px | Eingabefelder, Skip-Link, Icon-Flächen |
| `--radius-lg` | 18 px | Karten, Dialoge |
| `--radius-pill` | 999 px | Buttons, Pillen und Badges |

`border-radius: 50%` bleibt als Literal stehen, wo ein echter Kreis
gemeint ist (runde Buttons, Illustrations-Zuschnitt): das ist eine
Form-Aussage, keine Stilstufe.

## Layout

- `--width-content` (900 px) ist die Lesebreite für Hero, Sections,
  Builder und Footer.
- Der Player ist bewusst schmaler (480 px), damit die Illustration im
  Blickzentrum bleibt.
- Volle Höhe immer über `100dvh`, plus `env(safe-area-inset-bottom)` bei
  allem, was am unteren Bildschirmrand klebt.

## Grössen von Icons und Illustrationen

Diese Werte sind absichtlich **nicht** tokenisiert, sie gehören zur
jeweiligen Komponente:

- `.icon` ist mit `1.25em` an die Textgrösse gekoppelt und skaliert
  automatisch mit. Nur wo ein Icon unabhängig vom Text eine feste Grösse
  braucht (runde Buttons, Routinen-Icon, Abschluss-Icon), wird in `rem`
  überschrieben.
- Illustrationen: 82 px im Raster (256er-Thumb), 110 px im Dialog,
  bis 300 px im Player (jeweils 512er-Bild). Der Bild-Hintergrund ist ein
  flaches Lavendel (`#EDEBFA`), passend zur Indigo-Palette.
- Alles, was angetippt wird, ist mindestens 44 × 44 px (`2.75rem`).

## Bewegung

- Übergänge sind kurz (0.1 - 0.15 s) und beschränken sich auf `transform`
  und Farben.
- Die Atem-Animation im Player läuft 4 s pro Zyklus und pausiert, sobald
  der Player pausiert.
- `prefers-reduced-motion: reduce` schaltet **alle** Animationen und
  Transitions ab, inklusive Pseudoelemente.

## Fokus

Ein einziger Fokus-Stil für die ganze App: `3px solid var(--accent-strong)`
mit 2 px Abstand, gesetzt über `:focus-visible`. Hover-Effekte dürfen den
Fokus nie ersetzen, sie sind zusätzlich.
