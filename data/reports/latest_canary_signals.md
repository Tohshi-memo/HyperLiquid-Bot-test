# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T01:28:49.814450+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0213` n `13`; crypto_alt avg `-0.0226` n `239`; crypto_major avg `-0.0087` n `8`; equity avg `-0.0092` n `168`; fx avg `0.0027` n `6`; index avg `-0.0029` n `27`; metal avg `-0.0081` n `20`; unknown avg `-0.1568` n `1256`
- 1h: commodity avg `-0.1826` n `13`; crypto_alt avg `-0.1714` n `239`; crypto_major avg `-0.1626` n `8`; equity avg `0.0155` n `168`; fx avg `0.0028` n `6`; index avg `-0.0026` n `27`; metal avg `-0.0033` n `20`; unknown avg `0.8081` n `1252`
- 4h: commodity avg `0.0401` n `13`; crypto_alt avg `0.016` n `239`; crypto_major avg `-0.0419` n `8`; equity avg `0.1077` n `168`; fx avg `0.0068` n `6`; index avg `0.0134` n `27`; metal avg `0.0069` n `20`; unknown avg `2.4647` n `1224`
- 24h: commodity avg `0.1397` n `13`; crypto_alt avg `-3.7943` n `239`; crypto_major avg `-1.8208` n `8`; equity avg `-0.0977` n `168`; fx avg `-0.0033` n `6`; index avg `-0.0308` n `27`; metal avg `0.0161` n `20`; unknown avg `0.46` n `1063`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1435`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1259`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.123`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0581`, n `668`, weak_sample_signal
