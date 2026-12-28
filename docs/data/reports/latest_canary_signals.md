# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T17:07:30.756699+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.27` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.033` n `13`; crypto_alt avg `-0.1084` n `240`; crypto_major avg `-0.1049` n `8`; equity avg `-0.0629` n `206`; fx avg `0.0028` n `6`; index avg `-0.005` n `27`; metal avg `0.0059` n `21`; unknown avg `2.1902` n `1364`
- 1h: commodity avg `-0.0531` n `13`; crypto_alt avg `-0.1827` n `240`; crypto_major avg `0.1675` n `8`; equity avg `0.2991` n `206`; fx avg `-0.0052` n `6`; index avg `0.0349` n `27`; metal avg `-0.0598` n `21`; unknown avg `18.065` n `1342`
- 4h: commodity avg `-0.5249` n `13`; crypto_alt avg `-0.4143` n `240`; crypto_major avg `0.1511` n `8`; equity avg `0.6507` n `206`; fx avg `-0.0397` n `6`; index avg `0.0685` n `27`; metal avg `-0.0084` n `21`; unknown avg `18.8562` n `1298`
- 24h: commodity avg `-0.9364` n `13`; crypto_alt avg `-3.7558` n `240`; crypto_major avg `-2.5893` n `8`; equity avg `-1.6282` n `206`; fx avg `0.0573` n `6`; index avg `-0.0859` n `27`; metal avg `-0.4956` n `21`; unknown avg `23.3943` n `989`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1871`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1258`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
