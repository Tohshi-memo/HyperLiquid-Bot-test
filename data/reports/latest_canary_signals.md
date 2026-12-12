# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T22:52:32.380437+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0067` n `13`; crypto_alt avg `0.0202` n `240`; crypto_major avg `-0.0262` n `8`; equity avg `-0.0039` n `169`; fx avg `-0.0013` n `6`; index avg `-0.0036` n `27`; metal avg `-0.0028` n `21`; unknown avg `-0.0621` n `1274`
- 1h: commodity avg `-0.0132` n `13`; crypto_alt avg `-0.1822` n `240`; crypto_major avg `0.0625` n `8`; equity avg `0.0282` n `169`; fx avg `-0.0008` n `6`; index avg `0.0032` n `27`; metal avg `0.0085` n `21`; unknown avg `-0.2562` n `1256`
- 4h: commodity avg `-0.0039` n `13`; crypto_alt avg `0.147` n `240`; crypto_major avg `0.5153` n `8`; equity avg `0.0332` n `169`; fx avg `0.0077` n `6`; index avg `0.0029` n `27`; metal avg `0.0105` n `21`; unknown avg `4.1175` n `1182`
- 24h: commodity avg `-0.0122` n `13`; crypto_alt avg `-0.3974` n `240`; crypto_major avg `1.0588` n `8`; equity avg `0.3881` n `169`; fx avg `0.0041` n `6`; index avg `-0.0043` n `27`; metal avg `0.0445` n `21`; unknown avg `1.2454` n `1105`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1594`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1367`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1096`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
