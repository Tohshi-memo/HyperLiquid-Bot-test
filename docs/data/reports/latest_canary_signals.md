# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T22:37:35.443886+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0093` n `13`; crypto_alt avg `-0.1605` n `240`; crypto_major avg `-0.2465` n `8`; equity avg `-0.1836` n `169`; fx avg `0.0207` n `6`; index avg `-0.0163` n `27`; metal avg `-0.0241` n `21`; unknown avg `0.7644` n `1272`
- 1h: commodity avg `-0.0754` n `13`; crypto_alt avg `-0.2222` n `240`; crypto_major avg `-0.2615` n `8`; equity avg `-0.1544` n `169`; fx avg `-0.0096` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0249` n `21`; unknown avg `229.4393` n `1252`
- 4h: commodity avg `-0.1374` n `13`; crypto_alt avg `-0.6908` n `240`; crypto_major avg `-0.6349` n `8`; equity avg `-0.74` n `169`; fx avg `-0.0587` n `6`; index avg `-0.0676` n `27`; metal avg `-0.3178` n `21`; unknown avg `2.9217` n `1174`
- 24h: commodity avg `0.0245` n `13`; crypto_alt avg `-1.9141` n `240`; crypto_major avg `-3.9125` n `8`; equity avg `-5.2767` n `169`; fx avg `-0.1521` n `6`; index avg `-0.5964` n `27`; metal avg `-1.4393` n `21`; unknown avg `559.6108` n `1050`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1502`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1355`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
