# S.T vs Benchmark Red — V2 Fair-Search AI

**Games:** 403,500
**S.T win rate:** 91.51%

## Fair-play checks

- Both decks use the same legal-action generator, evaluator, and one-ply action search.
- The evaluator uses its own hand and public zones only; opponent hidden-card identities and future library order are not consulted.
- Every run aborts instead of recording results if the legality checker encounters an impossible action.
- Combat searches multiple attack combinations; the defender uses the same public-information blocking heuristic for either deck.

## Card signals

| Card | Drawn WR | Not drawn WR | Delta | Cast WR | Cast rate |
|---|---:|---:|---:|---:|---:|
| Servitor | 93.44% | 87.70% | +5.74 pp | 93.73% | 64.99% |
| Eradicator S.T | 93.04% | 88.73% | +4.31 pp | 95.00% | 57.71% |
| Drop Pod S.T | 92.95% | 88.79% | +4.16 pp | 93.21% | 57.40% |
| Terminator S.T | 92.79% | 89.03% | +3.76 pp | 93.29% | 65.50% |
| Pyroclast Squad S.T | 92.77% | 89.06% | +3.71 pp | 93.58% | 64.28% |
| Exterminatus S.T | 88.94% | 92.23% | -3.29 pp | 0.00% | 0.00% |
| Vindicator S.T | 90.15% | 92.35% | -2.20 pp | 92.39% | 4.24% |
| Infernus S.T | 91.94% | 90.71% | +1.23 pp | 93.08% | 61.39% |
| Whirlwind S.T | 91.17% | 92.12% | -0.95 pp | 93.55% | 47.79% |
| Servo-Skull | 91.04% | 91.65% | -0.61 pp | 91.07% | 22.05% |
| Demolitionist S.T | 91.57% | 91.41% | +0.16 pp | 93.25% | 47.05% |

## Limits

- V2 is stronger and fairer than v1, but it is not a complete Magic stack/priority engine or expert-human-equivalent AI.
- Instant-speed response windows and some corner cases remain simplified.
- Do not rebalance an individual card until paired same-seed A/B replacement tests are added.
