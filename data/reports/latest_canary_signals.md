# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T16:07:31.660351+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1346` n `13`; crypto_alt avg `0.1354` n `240`; crypto_major avg `0.4858` n `8`; equity avg `-0.0095` n `169`; fx avg `0.0055` n `6`; index avg `0.0154` n `27`; metal avg `0.0733` n `21`; unknown avg `3.0522` n `1251`
- 1h: commodity avg `-0.2075` n `13`; crypto_alt avg `-0.3402` n `240`; crypto_major avg `-0.1609` n `8`; equity avg `-0.4094` n `169`; fx avg `-0.0128` n `6`; index avg `-0.0349` n `27`; metal avg `-0.0833` n `21`; unknown avg `2.5231` n `1253`
- 4h: commodity avg `-0.1374` n `13`; crypto_alt avg `0.3724` n `240`; crypto_major avg `0.7562` n `8`; equity avg `0.9004` n `169`; fx avg `-0.0683` n `6`; index avg `0.1117` n `27`; metal avg `-0.1119` n `21`; unknown avg `2.8382` n `1255`
- 24h: commodity avg `-0.1136` n `13`; crypto_alt avg `-0.2484` n `240`; crypto_major avg `-0.2924` n `8`; equity avg `0.123` n `169`; fx avg `-0.0899` n `6`; index avg `0.0588` n `27`; metal avg `-0.6369` n `21`; unknown avg `3.1393` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1685`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1188`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
