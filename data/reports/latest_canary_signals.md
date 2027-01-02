# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T04:52:26.981825+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.19` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0024` n `13`; crypto_alt avg `0.0241` n `240`; crypto_major avg `-0.0989` n `8`; equity avg `-0.1155` n `212`; fx avg `-0.0013` n `6`; index avg `-0.0031` n `27`; metal avg `-0.0206` n `21`; unknown avg `0.5338` n `1499`
- 1h: commodity avg `0.1887` n `13`; crypto_alt avg `-0.3101` n `240`; crypto_major avg `-0.4288` n `8`; equity avg `-0.2504` n `212`; fx avg `-0.0007` n `6`; index avg `-0.0053` n `27`; metal avg `0.0095` n `21`; unknown avg `0.3877` n `1457`
- 4h: commodity avg `0.4152` n `13`; crypto_alt avg `-0.5255` n `240`; crypto_major avg `0.2343` n `8`; equity avg `-0.3166` n `212`; fx avg `-0.0066` n `6`; index avg `0.0006` n `27`; metal avg `-0.0631` n `21`; unknown avg `39.9976` n `1447`
- 24h: commodity avg `1.2823` n `13`; crypto_alt avg `-3.6135` n `240`; crypto_major avg `-3.1647` n `8`; equity avg `-1.6176` n `212`; fx avg `-0.0364` n `6`; index avg `-0.2007` n `27`; metal avg `-0.2029` n `21`; unknown avg `2.0827` n `1115`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1838`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1529`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1472`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1413`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1377`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1353`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
