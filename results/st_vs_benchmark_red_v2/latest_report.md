# S.T vs Benchmark Red — V2 Fair-Search AI

**Games:** 414,000
**S.T win rate:** 91.51%

## Fair-play checks

- Both decks use the same legal-action generator, evaluator, and one-ply action search.
- The evaluator uses its own hand and public zones only; opponent hidden-card identities and future library order are not consulted.
- Every run aborts instead of recording results if the legality checker encounters an impossible action.
- Combat searches multiple attack combinations; the defender uses the same public-information blocking heuristic for either deck.

## Card signals

| Card | Drawn WR | Not drawn WR | Delta | Cast WR | Cast rate |
|---|---:|---:|---:|---:|---:|
| Servitor | 93.43% | 87.70% | +5.73 pp | 93.72% | 65.00% |
| Eradicator S.T | 93.05% | 88.71% | +4.34 pp | 95.01% | 57.69% |
| Drop Pod S.T | 92.94% | 88.79% | +4.15 pp | 93.21% | 57.42% |
| Terminator S.T | 92.78% | 89.03% | +3.75 pp | 93.28% | 65.50% |
| Pyroclast Squad S.T | 92.77% | 89.05% | +3.72 pp | 93.58% | 64.29% |
| Exterminatus S.T | 88.95% | 92.22% | -3.27 pp | 0.00% | 0.00% |
| Vindicator S.T | 90.14% | 92.35% | -2.21 pp | 92.35% | 4.25% |
| Infernus S.T | 91.94% | 90.70% | +1.24 pp | 93.08% | 61.39% |
| Whirlwind S.T | 91.17% | 92.10% | -0.93 pp | 93.54% | 47.80% |
| Servo-Skull | 91.01% | 91.66% | -0.64 pp | 91.04% | 22.05% |
| Demolitionist S.T | 91.56% | 91.42% | +0.14 pp | 93.24% | 47.02% |

## Limits

- V2 is stronger and fairer than v1, but it is not a complete Magic stack/priority engine or expert-human-equivalent AI.
- Instant-speed response windows and some corner cases remain simplified.
- Do not rebalance an individual card until paired same-seed A/B replacement tests are added.
