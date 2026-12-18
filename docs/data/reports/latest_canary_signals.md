# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T08:37:41.058012+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0045` n `13`; crypto_alt avg `-0.3963` n `240`; crypto_major avg `-0.2121` n `8`; equity avg `0.0803` n `170`; fx avg `0.0095` n `6`; index avg `0.009` n `27`; metal avg `-0.047` n `21`; unknown avg `0.0018` n `1277`
- 1h: commodity avg `-0.1019` n `13`; crypto_alt avg `-0.2181` n `240`; crypto_major avg `-0.3056` n `8`; equity avg `0.5061` n `170`; fx avg `0.026` n `6`; index avg `0.04` n `27`; metal avg `-0.0147` n `21`; unknown avg `-0.1527` n `1183`
- 4h: commodity avg `-0.1753` n `13`; crypto_alt avg `-0.3435` n `240`; crypto_major avg `-0.1325` n `8`; equity avg `0.3389` n `170`; fx avg `0.0187` n `6`; index avg `0.0313` n `27`; metal avg `-0.0398` n `21`; unknown avg `0.0007` n `1147`
- 24h: commodity avg `-0.2502` n `13`; crypto_alt avg `1.1584` n `240`; crypto_major avg `-0.6052` n `8`; equity avg `1.6524` n `170`; fx avg `-0.057` n `6`; index avg `0.2188` n `27`; metal avg `-0.0244` n `21`; unknown avg `281.4159` n `1108`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1338`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1338`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1272`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1233`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1108`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0771`, n `668`, weak_sample_signal
