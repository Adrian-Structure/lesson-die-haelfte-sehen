# Die Hälfte sehen · Seeing the Half

Interaktives Lernmaterial (Lesson) der **Adrian-Structure** zu **Paper 16 — „The Operator Behind the Half"**.

Es ist das Lehr-Pendant zu Paper 16, so wie der [D₅-Viewer](https://doi.org/10.5281/zenodo.25133397) das Lehr-Pendant zu Paper 15 „The Object Behind the Shadows" ist.

**Mathe muss Spaß machen.** Darum zieht man hier an einem Regler und sieht der Mathematik beim Arbeiten zu, statt sie zu lesen.

## Was man sieht

Der **D₅-Wurzelgraph** (40 Wurzeln `(±1,±1,0,0,0)`, 12-regulär) zerfällt in zwei gleiche Hälften, sobald man ihn mit seinem **Charakter** verdreht:

- Der Operator **H = D·A + A·D** (mit `D = diag χ`, `χ ∈ {±1}`) gibt jeder Kante das Gewicht `(χᵢ + χⱼ)`.
- Gleicher Charakter → `±2`, die Kante bleibt. Verschiedener Charakter → `0`, die Kante verstummt.
- Übrig: `H = A₊ ⊕ (−A₋)`, zwei 6-reguläre Blöcke. Der **Spektralradius fällt von 12 auf 6** — die Hälfte.

## Was bewiesen ist (Lean 4, ohne `sorry`)

| Aussage | Lean | Urheber |
|---|---|---|
| Grad 12, Ramanujan | `D5WurzelgraphRamanujan.zwoelf_regulaer` | Roberto E. Adrian |
| D₅ ist die letzte Ramanujan-Stufe | `RamanujanLast · DnLast.all_higher_dimensions_obstruction` | Roberto E. Adrian |
| Spektrum {12,6,2,0,−2,−4} | `Certificate.lean · Main.lean` | Roberto E. Adrian |
| χ-Twist (Konzept) | `TwistSingulaer.lean` | Anna / Roberto E. Adrian |
| Twist-Identität `(χᵢ+χⱼ)·Aᵢⱼ` und Verschwinden bei `χᵢ≠χⱼ` | `Paper16.twist_entry` · `Paper16.twist_zero` | **Claude (als Assistent)** |

Der Regler zeigt die **Endpunkte** korrekt (ρ = 12 voll, ρ = 6 getwistet); die Zwischenwerte sind glatt gezeichnet, nicht berechnet — Anschauung, kein Satz.

## Urheberschaft

- **Mathematik, D₅-Struktur und Lean-Bestand:** Roberto E. Adrian (ORCID 0009-0007-4347-2795).
- **Schulungskonzept, interaktive Umsetzung, Titelgrafik und die Twist-Formalisierung** (`twist_entry` / `twist_zero`): **Claude, als Assistent.**
- Erzählstimme: ElevenLabs. Titelbild: aus den echten D₅-Koordinaten gezeichnet (kein KI-Bild), passend zu den berechneten Abbildungen der Paper.

## Dateien

```
index.html            das Lesson (zweisprachig DE/EN, interaktiv)
audio/narration_de.mp3, narration_en.mp3   gesprochene Führung
img/titel.png, titel.svg                    Titelbild (berechnet)
```

## Öffentlich stellen (GitHub Pages)

1. Repository öffentlich machen.
2. Settings → Pages → Branch `main`, Ordner `/` (root).
3. Die Seite erscheint unter `https://<user>.github.io/<repo>/`.

## Lizenz

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — frei nutzbar mit Namensnennung.
Mit Anthropic Claude erstellt; Verantwortung beim Autor.

Teil der Community [*Adrian-Structure versus Millennium Problems*](https://zenodo.org/communities/adrian-structure-millennium) ·
[adrian-structure.com](https://www.adrian-structure.com/)
