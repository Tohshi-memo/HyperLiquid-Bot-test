# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T00:22:27.588777+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.021` n `13`; crypto_alt avg `0.2646` n `240`; crypto_major avg `0.4603` n `8`; equity avg `-0.0645` n `169`; fx avg `-0.0312` n `6`; index avg `0.0007` n `27`; metal avg `0.012` n `21`; unknown avg `2.3553` n `1271`
- 1h: commodity avg `0.1157` n `13`; crypto_alt avg `0.2156` n `240`; crypto_major avg `0.4467` n `8`; equity avg `-0.0996` n `169`; fx avg `-0.0241` n `6`; index avg `-0.0179` n `27`; metal avg `0.0912` n `21`; unknown avg `1.9321` n `1245`
- 4h: commodity avg `0.068` n `13`; crypto_alt avg `-0.2791` n `240`; crypto_major avg `-0.0116` n `8`; equity avg `-0.2308` n `169`; fx avg `-0.0097` n `6`; index avg `-0.0055` n `27`; metal avg `0.0711` n `21`; unknown avg `-0.557` n `1185`
- 24h: commodity avg `0.1188` n `13`; crypto_alt avg `-0.0315` n `240`; crypto_major avg `0.9849` n `8`; equity avg `0.017` n `169`; fx avg `-0.0068` n `6`; index avg `0.0362` n `27`; metal avg `0.1313` n `21`; unknown avg `-0.4173` n `1044`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1461`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1415`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.13`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
