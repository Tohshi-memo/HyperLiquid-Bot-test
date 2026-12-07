# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T16:07:50.038227+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0728` n `13`; crypto_alt avg `-0.0769` n `240`; crypto_major avg `-0.0565` n `8`; equity avg `-0.031` n `169`; fx avg `-0.0057` n `6`; index avg `-0.0098` n `27`; metal avg `0.0157` n `21`; unknown avg `-0.0665` n `1242`
- 1h: commodity avg `-0.0454` n `13`; crypto_alt avg `0.4836` n `240`; crypto_major avg `0.6821` n `8`; equity avg `-0.5082` n `169`; fx avg `0.0273` n `6`; index avg `-0.0539` n `27`; metal avg `-0.1529` n `21`; unknown avg `-0.0185` n `1242`
- 4h: commodity avg `-0.1442` n `13`; crypto_alt avg `0.1141` n `240`; crypto_major avg `-0.2294` n `8`; equity avg `-1.5885` n `169`; fx avg `-0.0096` n `6`; index avg `-0.1406` n `27`; metal avg `-0.126` n `21`; unknown avg `1.0897` n `1252`
- 24h: commodity avg `-0.4074` n `13`; crypto_alt avg `0.3834` n `240`; crypto_major avg `0.1982` n `8`; equity avg `-3.4109` n `169`; fx avg `-0.0569` n `6`; index avg `-0.2778` n `27`; metal avg `-0.4159` n `21`; unknown avg `0.1129` n `1027`

## Correlations

- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1354`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1206`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
