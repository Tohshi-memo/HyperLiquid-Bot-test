# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T05:52:31.129343+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.09` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0111` n `13`; crypto_alt avg `0.117` n `240`; crypto_major avg `0.0618` n `8`; equity avg `-0.0307` n `212`; fx avg `0.0055` n `6`; index avg `-0.0129` n `27`; metal avg `0.011` n `21`; unknown avg `1.6411` n `1503`
- 1h: commodity avg `0.3165` n `13`; crypto_alt avg `-0.1518` n `240`; crypto_major avg `-0.3063` n `8`; equity avg `-0.0961` n `212`; fx avg `0.0085` n `6`; index avg `-0.0169` n `27`; metal avg `-0.0156` n `21`; unknown avg `12.5019` n `1477`
- 4h: commodity avg `0.2997` n `13`; crypto_alt avg `-0.925` n `240`; crypto_major avg `-0.7675` n `8`; equity avg `-0.5859` n `212`; fx avg `0.0092` n `6`; index avg `-0.029` n `27`; metal avg `-0.0383` n `21`; unknown avg `40.5668` n `1447`
- 24h: commodity avg `1.6017` n `13`; crypto_alt avg `-3.6771` n `240`; crypto_major avg `-3.455` n `8`; equity avg `-1.7547` n `212`; fx avg `-0.0287` n `6`; index avg `-0.2226` n `27`; metal avg `-0.2119` n `21`; unknown avg `1.8539` n `1111`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2185`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1546`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1464`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1429`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1367`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1319`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1257`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1254`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1167`, n `668`, weak_sample_signal
