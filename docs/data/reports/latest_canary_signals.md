# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T19:07:28.886331+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.77` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0569` n `13`; crypto_alt avg `0.076` n `240`; crypto_major avg `0.0113` n `8`; equity avg `0.0196` n `206`; fx avg `0.0009` n `6`; index avg `-0.0005` n `27`; metal avg `0.0496` n `21`; unknown avg `-0.0521` n `1348`
- 1h: commodity avg `0.0312` n `13`; crypto_alt avg `0.091` n `240`; crypto_major avg `-0.1461` n `8`; equity avg `0.3276` n `206`; fx avg `-0.002` n `6`; index avg `0.0294` n `27`; metal avg `0.0773` n `21`; unknown avg `0.39` n `1346`
- 4h: commodity avg `-0.0828` n `13`; crypto_alt avg `-0.2576` n `240`; crypto_major avg `-0.1572` n `8`; equity avg `0.2238` n `206`; fx avg `-0.0174` n `6`; index avg `0.0329` n `27`; metal avg `0.041` n `21`; unknown avg `157.0902` n `1302`
- 24h: commodity avg `-0.8354` n `13`; crypto_alt avg `-3.6796` n `240`; crypto_major avg `-3.3516` n `8`; equity avg `-1.3913` n `206`; fx avg `0.0544` n `6`; index avg `-0.0614` n `27`; metal avg `-0.4854` n `21`; unknown avg `175.7574` n `991`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1357`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1257`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1188`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
