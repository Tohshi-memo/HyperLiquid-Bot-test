# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T01:52:30.155047+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0169` n `13`; crypto_alt avg `-0.3482` n `240`; crypto_major avg `-0.2792` n `8`; equity avg `-0.233` n `169`; fx avg `0.0036` n `6`; index avg `-0.0109` n `27`; metal avg `0.0072` n `21`; unknown avg `22.4543` n `1271`
- 1h: commodity avg `0.0231` n `13`; crypto_alt avg `0.3628` n `240`; crypto_major avg `0.6753` n `8`; equity avg `0.0733` n `169`; fx avg `0.0065` n `6`; index avg `0.013` n `27`; metal avg `-0.003` n `21`; unknown avg `24.093` n `1257`
- 4h: commodity avg `0.0154` n `13`; crypto_alt avg `0.1821` n `240`; crypto_major avg `0.0106` n `8`; equity avg `-0.0814` n `169`; fx avg `-0.0312` n `6`; index avg `-0.0964` n `27`; metal avg `-0.0118` n `21`; unknown avg `503.1625` n `1225`
- 24h: commodity avg `0.1417` n `13`; crypto_alt avg `3.3733` n `240`; crypto_major avg `1.337` n `8`; equity avg `0.8022` n `169`; fx avg `0.0453` n `6`; index avg `-0.0076` n `27`; metal avg `-0.0036` n `21`; unknown avg `250.3546` n `1048`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1183`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
