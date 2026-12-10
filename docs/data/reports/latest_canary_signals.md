# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T08:37:25.848601+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0352` n `13`; crypto_alt avg `-0.1501` n `240`; crypto_major avg `-0.277` n `8`; equity avg `-0.2545` n `169`; fx avg `0.0145` n `6`; index avg `-0.03` n `27`; metal avg `-0.0217` n `21`; unknown avg `-0.0431` n `1270`
- 1h: commodity avg `0.0077` n `13`; crypto_alt avg `-0.3438` n `240`; crypto_major avg `-0.7983` n `8`; equity avg `-0.5982` n `169`; fx avg `-0.0273` n `6`; index avg `-0.0785` n `27`; metal avg `-0.139` n `21`; unknown avg `0.7182` n `1216`
- 4h: commodity avg `-0.1696` n `13`; crypto_alt avg `0.223` n `240`; crypto_major avg `-0.9427` n `8`; equity avg `-0.8081` n `169`; fx avg `-0.0383` n `6`; index avg `-0.0998` n `27`; metal avg `-0.2399` n `21`; unknown avg `190.2583` n `1122`
- 24h: commodity avg `-0.4862` n `13`; crypto_alt avg `1.2882` n `240`; crypto_major avg `0.4601` n `8`; equity avg `1.7439` n `169`; fx avg `-0.0306` n `6`; index avg `0.0734` n `27`; metal avg `-0.1486` n `21`; unknown avg `49.0692` n `1028`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1382`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0637`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
