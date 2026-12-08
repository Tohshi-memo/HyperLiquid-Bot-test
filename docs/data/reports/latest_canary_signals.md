# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T21:52:30.689450+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.19` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0076` n `13`; crypto_alt avg `0.0229` n `240`; crypto_major avg `0.1104` n `8`; equity avg `0.024` n `169`; fx avg `-0.0047` n `6`; index avg `0.0029` n `27`; metal avg `0.0218` n `21`; unknown avg `-0.1259` n `1274`
- 1h: commodity avg `0.0054` n `13`; crypto_alt avg `-0.1322` n `240`; crypto_major avg `-0.0805` n `8`; equity avg `-0.1268` n `169`; fx avg `-0.0145` n `6`; index avg `-0.0222` n `27`; metal avg `-0.0304` n `21`; unknown avg `41.6611` n `1228`
- 4h: commodity avg `-0.0077` n `13`; crypto_alt avg `0.0412` n `240`; crypto_major avg `0.5337` n `8`; equity avg `-0.0084` n `169`; fx avg `-0.0008` n `6`; index avg `0.0203` n `27`; metal avg `-0.0107` n `21`; unknown avg `2.1133` n `1203`
- 24h: commodity avg `0.267` n `13`; crypto_alt avg `0.3344` n `240`; crypto_major avg `-0.0579` n `8`; equity avg `0.6773` n `169`; fx avg `0.1238` n `6`; index avg `0.1583` n `27`; metal avg `-0.2235` n `21`; unknown avg `3.1891` n `1130`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1429`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1351`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
