# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T08:52:26.860930+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.027` n `13`; crypto_alt avg `0.5807` n `240`; crypto_major avg `0.6939` n `8`; equity avg `0.0309` n `169`; fx avg `-0.0296` n `6`; index avg `-0.0004` n `27`; metal avg `-0.0459` n `21`; unknown avg `0.9058` n `1272`
- 1h: commodity avg `0.0182` n `13`; crypto_alt avg `0.5826` n `240`; crypto_major avg `0.4688` n `8`; equity avg `-0.2452` n `169`; fx avg `-0.0303` n `6`; index avg `-0.0172` n `27`; metal avg `-0.0708` n `21`; unknown avg `3.3312` n `1208`
- 4h: commodity avg `0.3396` n `13`; crypto_alt avg `1.3452` n `240`; crypto_major avg `0.7551` n `8`; equity avg `0.2247` n `169`; fx avg `0.0179` n `6`; index avg `0.0459` n `27`; metal avg `-0.0414` n `21`; unknown avg `3.3595` n `1186`
- 24h: commodity avg `-0.8206` n `13`; crypto_alt avg `0.7226` n `240`; crypto_major avg `-2.6836` n `8`; equity avg `2.7919` n `169`; fx avg `0.093` n `6`; index avg `0.0353` n `27`; metal avg `-0.3156` n `21`; unknown avg `12.6608` n `1134`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.107`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.105`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
