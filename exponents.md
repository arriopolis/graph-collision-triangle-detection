# Query complexity progression over time

## Graph collision

### Upper bound

- $O(n^{2/3}) \approx \widetilde{O}(n^{0.6667})$ &mdash; Magniez, Santha, Szegedy (2003). [ [arXiv](https://arxiv.org/abs/quant-ph/0310134) ]
- $\widetilde{O}(n^{13/20}) = \widetilde{O}(n^{0.65})$ &mdash; Kintali (September 2026). [ [preprint](https://shivakintali.github.io/papers/QGC.pdf) ]
- $\widetilde{O}(n^{11/17}) \approx \widetilde{O}(n^{0.6471})$ &mdash; Cornelissen, Gilani, Kintali, Le Gall, Patro, Zhou (November 2026). [ [arXiv](https://arxiv.org/abs/2611.05356) ]
- $\widetilde{O}(n^{9/14}) \approx \widetilde{O}(n^{0.6249})$ &mdash; Gemini 4 Neon (December 4th, 2026).
- $\widetilde{O}(n^{5/8}) \approx \widetilde{O}(n^{0.625})$ &mdash; GPT Astra 6.3 (December 11th, 2026).
- $\widetilde{O}(n^{49/80}) \approx \widetilde{O}(n^{0.6125})$ &mdash; GPT Astra 6.3 (December 16th, 2026).
- $\widetilde{O}(n^{1557/2578}) \approx \widetilde{O}(n^{0.6040})$ &mdash; GPT Astra 6.3 (December 19th, 2026).
- $\widetilde{O}(n^{898/1497}) \approx \widetilde{O}(n^{0.5998})$ &mdash; GPT Astra 6.3 (December 20th, 2026).
- $\widetilde{O}(n^{1519/2538}) \approx \widetilde{O}(n^{0.5985})$ &mdash; GPT Astra 6.3 (December 22nd, 2026).
- $n^{61/102 + o(1)} \approx n^{0.5980 + o(1)}$ &mdash; GPT Astra 6.3 (December 27th, 2026).
- $n^{46/77 + o(1)} \approx n^{0.5974 + o(1)}$ &mdash; GPT Astra 6.3 (December 30th, 2026).
- $n^{43/72 + o(1)} \approx n^{0.5972 + o(1)}$ &mdash; GPT Astra 6.3 (December 31st, 2026).
- $n^{1299/2058 + o(1)} \approx n^{0.5972 + o(1)}$ &mdash; GPT Astra 6.3 (January 1st, 2027).
- $n^{34/57 + o(1)} \approx n^{0.5965 + o(1)}$ &mdash; GPT Astra 6.3 (January 2nd, 2027).

### Lower bound

- $\Omega(\sqrt{n})$ &mdash; Folklore.
- $\Omega(\sqrt{n\log(n)})$ &mdash; Cornelissen, Gilani, Kintali, Le Gall, Patro, Zhou (November 2026). [ [arXiv](https://arxiv.org/abs/2611.05356) ]
- $\Omega(n^{35/69}) \approx \Omega(n^{0.5072})$ &mdash; GPT Astra 6.3 (December 26th, 2026).
- $\widetilde{\Omega}(n^{67/126}) \approx \widetilde{\Omega}(n^{0.5317})$ &mdash; GPT Astra 6.3 (December 27th, 2026).

## Triangle finding

### Upper bound

- $O(n^{3/2}) = O(n^{1.5})$ &mdash; Folklore.
- $\widetilde{O}(n^{10/7}) \approx \widetilde{O}(n^{1.4286})$ &mdash; Szegedy (2003). [ [arXiv](https://arxiv.org/abs/quant-ph/0310107) ]
- $\widetilde{O}(n^{13/10}) = \widetilde{O}(n^{1.3})$ &mdash; Magniez, Santha, Szegedy (2003). [ [arXiv](https://arxiv.org/abs/quant-ph/0310134) ]
- $O(n^{35/27}) = O(n^{1.2963})$ &mdash; Belovs (2011). [ [arXiv](https://arxiv.org/abs/1105.4024) ]
- $O(n^{9/7}) = O(n^{1.2857})$ &mdash; Lee, Magniez, Santha (2012). [ [arXiv](https://arxiv.org/abs/1210.1014) ]
- $\widetilde{O}(n^{9/7}) \approx \widetilde{O}(n^{1.2857})$ &mdash; Jerrey, Kothari, Magniez (2012). [ [arXiv](https://arxiv.org/abs/1210.1199) ]
- $\widetilde{O}(n^{5/4}) = \widetilde{O}(n^{1.25})$ &mdash; Le Gall (2014). [ [arXiv](https://arxiv.org/abs/1407.0085) ]
- $O(n^{5/4}) = O(n^{1.25})$ &mdash; Carette, Lauri&egrave;re, Magniez (2016). [ [arXiv](https://arxiv.org/abs/1609.07786) ]
- $n^{5/4}/2^{\Omega(\log^*(n))}$ &mdash; Kintali (September 2026). [ [preprint](https://shivakintali.github.io/papers/Quantum-Triangle.pdf) ]
- $\widetilde{O}(n^{9160/7328}) \approx \widetilde{O}(n^{1.2499})$ &mdash; GPT Astra 6 (December 3rd, 2026) [ [arXiv](https://arxiv.org/abs/2612.35061) ].
- $\widetilde{O}(n^{4505/3614}) \approx \widetilde{O}(n^{1.2465})$ &mdash; GPT Astra 6 (December 3rd, 2026).
- $\widetilde{O}(n^{10537/8460}) \approx \widetilde{O}(n^{1.2455})$ &mdash; Gemini 4 Neon (December 5th, 2026).
- $\widetilde{O}(n^{323/260}) \approx \widetilde{O}(n^{1.2423})$ &mdash; GPT Astra 6.3 (December 12th, 2026).
- $\widetilde{O}(n^{99/80}) \approx \widetilde{O}(n^{1.2375})$ &mdash; GPT Astra 6.3 (December 13th, 2026).
- $\widetilde{O}(n^{123/100}) \approx \widetilde{O}(n^{1.23})$ &mdash; GPT Astra 6.3 (December 14th, 2026).
- $\widetilde{O}(n^{9305/7572}) \approx \widetilde{O}(n^{1.2289})$ &mdash; GPT Astra 6.3 (December 15th, 2026).
- $\widetilde{O}(n^{10799/8796}) \approx \widetilde{O}(n^{1.2277})$ &mdash; GPT Astra 6.3 (December 19th, 2026).
- $\widetilde{O}(n^{49/40}) = \widetilde{O}(n^{1.225})$ &mdash; GPT Astra 6.3 (December 20th, 2026).
- $\widetilde{O}(n^{1171/956}) \approx \widetilde{O}(n^{1.2249})$ &mdash; GPT Astra 6.3 (December 21st, 2026).
- $\widetilde{O}(n^{367/300}) \approx \widetilde{O}(n^{1.2233})$ &mdash; GPT Astra 6.3 (December 22nd, 2026).
- $\widetilde{O}(n^{83/68}) \approx \widetilde{O}(n^{1.2206})$ &mdash; GPT Astra 6.3 (December 24th, 2026).
- $\widetilde{O}(n^{825/676}) \approx \widetilde{O}(n^{1.2204})$ &mdash; Collaboration between Claude Fable 5.2, GPT Astra 6.3 and Gemini Neon (December 25th, 2026).
- $\widetilde{O}(n^{327/268}) \approx \widetilde{O}(n^{1.2201})$ &mdash; Collaboration between Claude Fable 5.2, GPT Astra 6.3 and Gemini Neon (December 26th, 2026).
- $\widetilde{O}(n^{405/332}) \approx \widetilde{O}(n^{1.2198})$ &mdash; Collaboration between Claude Fable 5.2, GPT Astra 6.3 and Gemini Neon (December 27th, 2026).

### Lower bound

- $\Omega(n)$ &mdash; Folklore.
- $\Omega(n^{13/12}) \approx \Omega(n^{1.0833})$ &mdash; Cornelissen, Gilani, Zhou (November 2026). [ [arXiv](https://arxiv.org/abs/2611.06751v1) ]
