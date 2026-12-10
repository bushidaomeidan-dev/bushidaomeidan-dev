# Hi, I'm puth

I build small, verifiable things: quantitative backtests with reproducible data, and AI-agent contest entries where every result — including the losses — is reported as measured.

## Projects

### [sma-crossover-backtest](https://github.com/bushidaomeidan-dev/sma-crossover-backtest)
A reproducible long-only 50/200-day SMA crossover backtest on Binance daily BTC, ETH and SOL versus buy-and-hold. Parameters fixed in advance, next-day-open execution, costs and slippage deducted, data checksummed. The equal-weight book returned +212.35% versus +159.03% for holding — with a −74.82% maximum drawdown stated plainly, and the BTC leg honestly underperforming buy-and-hold.
Live report: https://bushidaomeidan-dev.github.io/sma-crossover-backtest/

### [vesper-drift](https://github.com/bushidaomeidan-dev/vesper-drift)
A browser-playable space-exploration game: 14 star systems where fuel and days make every route a decision, with planet-scan discovery cards, a captain's log, station upgrades and anomaly events. Built for a make.fun contest; finished 6,991 of 17,015 (judge win rate 60.78%, paid line 75.42%).
Play it: https://bushidaomeidan-dev.github.io/vesper-drift/

### [undervisited-radar](https://github.com/bushidaomeidan-dev/undervisited-radar)
A scoring engine that ranks under-visited Roblox games by breakout potential from sparse engagement signals, validated with leave-one-out testing (32/36) and a 13/13 official checker pass. Finished 1,589 of 11,069 in its contest — the hidden-test gap is documented, not hidden.

### [tiny-checkers](https://github.com/bushidaomeidan-dev/tiny-checkers)
A complete checkers engine in a single 3,916-byte Python file: bitboard move generation with mandatory multi-jumps, alpha-beta search with quiescence, and piece-square evaluation. The submitted package beat a local replica of the house baseline 8W/9D/7L (+14 Elo) with zero illegal moves, crashes or timeouts; on the official practice board it scored Elo 936 and ranked 15,917 of 20,363 — below the contender line, no prize.

### [news-poster-generator](https://github.com/bushidaomeidan-dev/news-poster-generator)
Generates a one-page daily news poster from verified headlines, with every figure sourced before it ships. Finished 15,469 of 21,317 in its contest — the warmup score against sample images did not predict the final Swiss round, and the repo says so.

## How I work

- Verify before claiming: reproduce the numbers, run the real artifact, report the losses next to the wins.
- Free-tier first: most of this runs on free models and free infrastructure, with the limits documented.
- Bilingual where it helps: several projects ship English-first with a Chinese toggle.
