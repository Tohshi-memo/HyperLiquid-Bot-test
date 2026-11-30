# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T05:52:29.923110+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.012` n `13`; crypto_alt avg `0.0831` n `239`; crypto_major avg `0.0018` n `8`; equity avg `0.1872` n `168`; fx avg `-0.0171` n `6`; index avg `0.0189` n `27`; metal avg `0.036` n `21`; unknown avg `81.1174` n `1265`
- 1h: commodity avg `-0.0058` n `13`; crypto_alt avg `0.0382` n `239`; crypto_major avg `-0.1381` n `8`; equity avg `0.1366` n `168`; fx avg `-0.0328` n `6`; index avg `0.038` n `27`; metal avg `-0.1195` n `21`; unknown avg `4.8727` n `1253`
- 4h: commodity avg `0.2496` n `13`; crypto_alt avg `0.435` n `239`; crypto_major avg `0.9032` n `8`; equity avg `0.8986` n `168`; fx avg `-0.1426` n `6`; index avg `0.1281` n `27`; metal avg `-0.0571` n `21`; unknown avg `1.3905` n `1241`
- 24h: commodity avg `0.143` n `13`; crypto_alt avg `0.9017` n `239`; crypto_major avg `1.6752` n `8`; equity avg `1.9964` n `168`; fx avg `-0.1191` n `6`; index avg `0.293` n `27`; metal avg `0.0082` n `20`; unknown avg `185.45` n `964`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1449`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1344`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.112`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0701`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0668`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
