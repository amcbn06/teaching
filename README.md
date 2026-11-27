# Teaching — Informatică

Lecții de informatică pentru olimpiadă, sub formă de prezentări LaTeX (Beamer). Fiecare lecție are sursa `.tex` și PDF-ul compilat; unele au și o variantă `-interactive.pdf`, pentru proiectat la oră.

## Algolymp

| Grupa | Lecții |
|---|---|
| [Clasa a IX-a](algolymp/09/) | 14 lecții: de la divizibilitate și sortări până la greedy, PINEX și backtracking |
| [Clasa a VIII-a](algolymp/08/) | Programare dinamică: [introducere](algolymp/08/12-dp-intro/08-12-dp-intro.pdf), [SCM și rucsac](algolymp/08/13-dp-scm-rucsac/08-13-dp-scm-rucsac.pdf) |
| Clasa a VI-a | [Tablouri 1D: secvențe](algolymp/06/1d-arrays-contiguous-segments/) · [Tablouri 2D: regiuni](algolymp/06/2d-arrays-regions/) · [Two Pointers](algolymp/06/two-pointers/) |
| Lot juniori | [Arbori indexați binar](algolymp/lot-juniori/aib/lot-juniori-aib.pdf) · [Dijkstra](algolymp/lot-juniori/dijkstra/lot-juniori-dijkstra.pdf) |
| Lot seniori | [Flux maxim de cost minim](algolymp/lot-seniori/min-cost-max-flow/lot-seniori-min-cost-max-flow.pdf) (cu implementări C++) |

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
