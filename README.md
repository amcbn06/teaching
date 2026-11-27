# Teaching — Informatică

Lecții de informatică pentru olimpiadă, sub formă de prezentări LaTeX (Beamer). Fiecare lecție are sursa `.tex` și PDF-ul compilat; unele au și o variantă `-interactive.pdf`, pentru proiectat la oră.

## Algolymp

| Grupa | Lecții |
|---|---|
| [Clasa a IX-a](algolymp/09/) | 14 lecții: de la divizibilitate și sortări până la greedy, PINEX și backtracking |
| [Clasa a VIII-a](algolymp/08/) | Programare dinamică: introducere, SCM și rucsac |
| [Clasa a VI-a](algolymp/06/) | Tablouri 1D și 2D, Two Pointers |
| [Lot juniori](algolymp/lot-juniori/) | Arbori indexați binar, Dijkstra |
| [Lot seniori](algolymp/lot-seniori/) | Flux maxim de cost minim (cu implementări C++) |

## Infogym

Lecții pentru grupele Infogym (7-8, 7-8 avansați, 11-12), cu probleme propuse: [infogym/](infogym/).

## Resurse

[resurse.md](resurse.md): site-uri de referință, cărți și platforme românești, utile pentru toate clasele.

## Structură

```
algolymp/<grupa>/<NN-topic>/   lecțiile Algolymp
infogym/<grupa>/<topic>/       lecțiile Infogym
resources/                     teme Beamer, template-uri, logo-uri
```

## Compilare

Necesită TeX Live sau MiKTeX. Din folderul lecției, de două ori (pentru cuprins):

```bash
cd algolymp/09/01-divisibility
pdflatex 09-01-divisibility.tex && pdflatex 09-01-divisibility.tex
```

## Licență

[![CC BY-NC-SA 4.0](https://img.shields.io/badge/licen%C8%9B%C4%83-CC%20BY--NC--SA%204.0-lightgrey.svg)](LICENSE)

Materialele pot fi folosite, distribuite și adaptate liber, în scop necomercial, cu menționarea sursei; adaptările se distribuie sub aceeași licență. Textul complet: [LICENSE](LICENSE) ([rezumat](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ro)).
