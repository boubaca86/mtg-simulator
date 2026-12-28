# S.T vs Benchmark Red — V2 Fair-Search AI

**Games:** 433,500
**S.T win rate:** 91.51%

## Fair-play checks

- Both decks use the same legal-action generator, evaluator, and one-ply action search.
- The evaluator uses its own hand and public zones only; opponent hidden-card identities and future library order are not consulted.
- Every run aborts instead of recording results if the legality checker encounters an impossible action.
- Combat searches multiple attack combinations; the defender uses the same public-information blocking heuristic for either deck.

## Card signals

| Card | Drawn WR | Not drawn WR | Delta | Cast WR | Cast rate |
|---|---:|---:|---:|---:|---:|
| Servitor | 93.43% | 87.70% | +5.73 pp | 93.72% | 65.01% |
| Eradicator S.T | 93.04% | 88.73% | +4.31 pp | 95.01% | 57.69% |
| Drop Pod S.T | 92.93% | 88.81% | +4.12 pp | 93.21% | 57.43% |
| Terminator S.T | 92.79% | 89.02% | +3.77 pp | 93.28% | 65.52% |
| Pyroclast Squad S.T | 92.79% | 89.02% | +3.77 pp | 93.59% | 64.29% |
| Exterminatus S.T | 88.93% | 92.23% | -3.30 pp | 0.00% | 0.00% |
| Vindicator S.T | 90.15% | 92.35% | -2.20 pp | 92.34% | 4.26% |
| Infernus S.T | 91.95% | 90.69% | +1.26 pp | 93.08% | 61.41% |
| Whirlwind S.T | 91.16% | 92.12% | -0.96 pp | 93.54% | 47.78% |
| Servo-Skull | 90.99% | 91.67% | -0.68 pp | 91.01% | 22.05% |
| Demolitionist S.T | 91.56% | 91.42% | +0.13 pp | 93.23% | 47.03% |

## Limits

- V2 is stronger and fairer than v1, but it is not a complete Magic stack/priority engine or expert-human-equivalent AI.
- Instant-speed response windows and some corner cases remain simplified.
- Do not rebalance an individual card until paired same-seed A/B replacement tests are added.
