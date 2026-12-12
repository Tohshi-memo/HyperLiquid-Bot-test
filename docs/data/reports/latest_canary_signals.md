# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T08:07:27.045795+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0539` n `13`; crypto_alt avg `0.0212` n `240`; crypto_major avg `0.0428` n `8`; equity avg `0.042` n `169`; fx avg `-0.0031` n `6`; index avg `0.0013` n `27`; metal avg `0.0005` n `21`; unknown avg `2.4327` n `1251`
- 1h: commodity avg `-0.0094` n `13`; crypto_alt avg `-0.0375` n `240`; crypto_major avg `-0.1158` n `8`; equity avg `-0.0726` n `169`; fx avg `-0.0046` n `6`; index avg `-0.0055` n `27`; metal avg `-0.0087` n `21`; unknown avg `2.7856` n `1249`
- 4h: commodity avg `-0.0876` n `13`; crypto_alt avg `-0.6336` n `240`; crypto_major avg `0.0526` n `8`; equity avg `-0.0076` n `169`; fx avg `-0.0094` n `6`; index avg `0.0033` n `27`; metal avg `-0.0129` n `21`; unknown avg `2.6674` n `1209`
- 24h: commodity avg `-0.7718` n `13`; crypto_alt avg `1.5219` n `240`; crypto_major avg `1.6524` n `8`; equity avg `2.3488` n `169`; fx avg `-0.0927` n `6`; index avg `0.3381` n `27`; metal avg `0.2812` n `21`; unknown avg `9.5374` n `1060`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1695`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
