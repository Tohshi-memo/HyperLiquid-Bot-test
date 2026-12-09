# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T09:37:31.223620+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.69` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0964` n `13`; crypto_alt avg `-0.1516` n `240`; crypto_major avg `-0.2164` n `8`; equity avg `-0.1192` n `169`; fx avg `-0.0052` n `6`; index avg `-0.009` n `27`; metal avg `0.0053` n `21`; unknown avg `0.6941` n `1274`
- 1h: commodity avg `-0.2385` n `13`; crypto_alt avg `-0.4925` n `240`; crypto_major avg `-0.2932` n `8`; equity avg `-0.143` n `169`; fx avg `-0.0036` n `6`; index avg `0.0139` n `27`; metal avg `-0.0013` n `21`; unknown avg `40.8198` n `1224`
- 4h: commodity avg `-0.2423` n `13`; crypto_alt avg `0.1654` n `240`; crypto_major avg `0.8831` n `8`; equity avg `0.0009` n `169`; fx avg `0.0466` n `6`; index avg `0.018` n `27`; metal avg `0.0318` n `21`; unknown avg `44.7577` n `1134`
- 24h: commodity avg `-0.3203` n `13`; crypto_alt avg `-2.099` n `240`; crypto_major avg `-0.0739` n `8`; equity avg `-2.2549` n `169`; fx avg `0.1303` n `6`; index avg `-0.1571` n `27`; metal avg `-0.1892` n `21`; unknown avg `0.4214` n `1080`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1722`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1096`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
