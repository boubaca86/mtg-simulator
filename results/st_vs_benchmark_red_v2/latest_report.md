# S.T vs Benchmark Red — V2 Fair-Search AI

**Games:** 405,500
**S.T win rate:** 91.51%

## Fair-play checks

- Both decks use the same legal-action generator, evaluator, and one-ply action search.
- The evaluator uses its own hand and public zones only; opponent hidden-card identities and future library order are not consulted.
- Every run aborts instead of recording results if the legality checker encounters an impossible action.
- Combat searches multiple attack combinations; the defender uses the same public-information blocking heuristic for either deck.

## Card signals

| Card | Drawn WR | Not drawn WR | Delta | Cast WR | Cast rate |
|---|---:|---:|---:|---:|---:|
| Servitor | 93.43% | 87.69% | +5.74 pp | 93.72% | 65.00% |
| Eradicator S.T | 93.04% | 88.72% | +4.32 pp | 95.00% | 57.70% |
| Drop Pod S.T | 92.94% | 88.78% | +4.16 pp | 93.21% | 57.41% |
| Terminator S.T | 92.79% | 89.02% | +3.77 pp | 93.28% | 65.50% |
| Pyroclast Squad S.T | 92.76% | 89.06% | +3.71 pp | 93.57% | 64.29% |
| Exterminatus S.T | 88.94% | 92.22% | -3.28 pp | 0.00% | 0.00% |
| Vindicator S.T | 90.14% | 92.34% | -2.20 pp | 92.36% | 4.24% |
| Infernus S.T | 91.94% | 90.70% | +1.24 pp | 93.08% | 61.39% |
| Whirlwind S.T | 91.17% | 92.10% | -0.94 pp | 93.55% | 47.79% |
| Servo-Skull | 91.03% | 91.65% | -0.62 pp | 91.06% | 22.06% |
| Demolitionist S.T | 91.56% | 91.40% | +0.16 pp | 93.25% | 47.04% |

## Limits

- V2 is stronger and fairer than v1, but it is not a complete Magic stack/priority engine or expert-human-equivalent AI.
- Instant-speed response windows and some corner cases remain simplified.
- Do not rebalance an individual card until paired same-seed A/B replacement tests are added.
