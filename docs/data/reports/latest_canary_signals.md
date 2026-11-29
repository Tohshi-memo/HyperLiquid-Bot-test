# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T17:52:32.469886+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.04` n `13`; crypto_alt avg `0.034` n `239`; crypto_major avg `0.0896` n `8`; equity avg `-0.0551` n `168`; fx avg `-0.0007` n `6`; index avg `-0.0093` n `27`; metal avg `0.0001` n `20`; unknown avg `2.4425` n `1267`
- 1h: commodity avg `0.0321` n `13`; crypto_alt avg `0.0159` n `239`; crypto_major avg `-0.0708` n `8`; equity avg `0.0965` n `168`; fx avg `-0.0014` n `6`; index avg `-0.0089` n `27`; metal avg `0.0024` n `20`; unknown avg `3.5719` n `1227`
- 4h: commodity avg `0.0539` n `13`; crypto_alt avg `0.6475` n `239`; crypto_major avg `0.8999` n `8`; equity avg `0.4544` n `168`; fx avg `0.0077` n `6`; index avg `0.0285` n `27`; metal avg `0.0593` n `20`; unknown avg `3.1461` n `1211`
- 24h: commodity avg `0.1308` n `13`; crypto_alt avg `1.0226` n `239`; crypto_major avg `1.8989` n `8`; equity avg `2.0129` n `168`; fx avg `0.0285` n `6`; index avg `0.227` n `27`; metal avg `0.0789` n `20`; unknown avg `2.1976` n `1042`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1616`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1468`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1315`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1255`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
