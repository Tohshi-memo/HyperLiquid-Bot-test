# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T08:37:26.844224+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0573` n `13`; crypto_alt avg `0.1578` n `240`; crypto_major avg `-0.0124` n `8`; equity avg `0.0402` n `170`; fx avg `0.0274` n `6`; index avg `0.0091` n `27`; metal avg `0.0135` n `21`; unknown avg `0.1196` n `1278`
- 1h: commodity avg `0.0717` n `13`; crypto_alt avg `0.2193` n `240`; crypto_major avg `-0.0352` n `8`; equity avg `0.2231` n `170`; fx avg `0.0272` n `6`; index avg `0.0573` n `27`; metal avg `-0.092` n `21`; unknown avg `0.3793` n `1168`
- 4h: commodity avg `-0.0721` n `13`; crypto_alt avg `0.4739` n `240`; crypto_major avg `0.548` n `8`; equity avg `0.5111` n `170`; fx avg `-0.0018` n `6`; index avg `0.0775` n `27`; metal avg `0.0471` n `21`; unknown avg `-0.0972` n `1150`
- 24h: commodity avg `0.9797` n `13`; crypto_alt avg `2.1914` n `240`; crypto_major avg `1.5614` n `8`; equity avg `3.6051` n `170`; fx avg `-0.1087` n `6`; index avg `0.3344` n `27`; metal avg `0.4022` n `21`; unknown avg `1.7595` n `1101`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1798`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0685`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0586`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0558`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0447`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0412`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0405`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0275`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0259`, n `668`, weak_sample_signal
