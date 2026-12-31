# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T09:37:29.797400+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0435` n `13`; crypto_alt avg `-0.0547` n `240`; crypto_major avg `0.0534` n `8`; equity avg `0.0338` n `209`; fx avg `0.0157` n `6`; index avg `-0.001` n `27`; metal avg `-0.0315` n `21`; unknown avg `0.1648` n `1505`
- 1h: commodity avg `0.1569` n `13`; crypto_alt avg `-0.2432` n `240`; crypto_major avg `-0.3694` n `8`; equity avg `-0.0545` n `209`; fx avg `0.0952` n `6`; index avg `0.0012` n `27`; metal avg `0.033` n `21`; unknown avg `3.9847` n `1461`
- 4h: commodity avg `0.2577` n `13`; crypto_alt avg `-0.4625` n `240`; crypto_major avg `-0.8491` n `8`; equity avg `-0.5844` n `209`; fx avg `0.0866` n `6`; index avg `-0.0557` n `27`; metal avg `-0.0159` n `21`; unknown avg `2.8249` n `1396`
- 24h: commodity avg `0.7242` n `13`; crypto_alt avg `1.8964` n `240`; crypto_major avg `2.8185` n `8`; equity avg `-1.012` n `209`; fx avg `-0.0269` n `6`; index avg `-0.1825` n `27`; metal avg `0.9768` n `21`; unknown avg `15.7706` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1657`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1639`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1379`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1362`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
