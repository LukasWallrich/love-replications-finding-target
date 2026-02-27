# Finding Your Replication Target

A [Reveal.js](https://revealjs.com/) presentation for **Love Replications Week** (Lunchtime Talk, 4 March 2026) by **Lukas Wallrich** (Birkbeck, University of London).

**[View the slides →](https://lukaswallrich.github.io/love-replications-finding-target/)**

---

## What's in the talk

The talk walks through four lenses for choosing a replication target in psychology:

1. **Replication Value** — the RV<sub>Cn</sub> formula (citations/year × 1/√n), the lively Meta-Psychology debate around it, and why qualitative judgment remains essential
2. **Personal Motivation** — why caring about the topic, method, or field matters when replications take months
3. **Feasibility** — transparency, technical requirements, and expertise; and why difficult replications can be richer than easy ones
4. **Prior Replications** — checking FLoRA Annotator and the FORRT Replication Database before committing

The presentation ends with a five-step decision funnel and three key takeaways.

---

## Repo structure

```
presentation/
  index.html        # main slide deck (Reveal.js 4.6)
  citations.js      # custom <cite> element renderer
  references.json   # bibliography entries
  images/           # figures and screenshots used in slides
```

### Citation system

Slides use custom `<cite key="...">` elements linked to `references.json`.

| Style | Usage | Renders as |
|---|---|---|
| Inline | `<cite key="smith2020"></cite>` | Smith et al. (2020) |
| Parenthetical | `<cite key="smith2020" parens></cite>` | (Smith et al., 2020) |
| Explicit | `<cite key="smith2020">Smith's (2020)</cite>` | Smith's (2020) |

All citations become DOI links if a `doi` field is present. A `#bibliography` element on the last slide is auto-populated.

---

## Useful links

- [FORRT Replication Database (FReD)](https://forrt.org/fred)
- [FLoRA Annotator](https://forrt.org/annotator)
- [Meta-Psychology debate on Replication Value](https://doi.org/10.15626/mp.2022.3300)
