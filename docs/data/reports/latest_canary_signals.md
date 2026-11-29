# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T18:15:14.692844+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0136` n `13`; crypto_alt avg `0.3454` n `239`; crypto_major avg `0.3577` n `8`; equity avg `0.0798` n `168`; fx avg `-0.0032` n `6`; index avg `0.0045` n `27`; metal avg `0.0236` n `20`; unknown avg `4.739` n `1259`
- 1h: commodity avg `0.054` n `13`; crypto_alt avg `0.5185` n `239`; crypto_major avg `0.6114` n `8`; equity avg `0.0558` n `168`; fx avg `-0.0009` n `6`; index avg `-0.0011` n `27`; metal avg `0.0351` n `20`; unknown avg `120.3613` n `1251`
- 4h: commodity avg `0.0749` n `13`; crypto_alt avg `1.0663` n `239`; crypto_major avg `1.2042` n `8`; equity avg `0.5247` n `168`; fx avg `0.0047` n `6`; index avg `0.0303` n `27`; metal avg `0.0542` n `20`; unknown avg `26.0157` n `1201`
- 24h: commodity avg `0.1524` n `13`; crypto_alt avg `1.2503` n `239`; crypto_major avg `2.125` n `8`; equity avg `1.9618` n `168`; fx avg `0.0239` n `6`; index avg `0.2174` n `27`; metal avg `0.1026` n `20`; unknown avg `6.0501` n `1036`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1509`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1323`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1278`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
