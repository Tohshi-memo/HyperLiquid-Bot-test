# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T23:22:37.832517+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0599` n `13`; crypto_alt avg `0.2278` n `240`; crypto_major avg `0.3226` n `8`; equity avg `0.2108` n `196`; fx avg `-0.0025` n `6`; index avg `0.0226` n `27`; metal avg `0.0347` n `21`; unknown avg `0.0026` n `1368`
- 1h: commodity avg `-0.0835` n `13`; crypto_alt avg `-0.0258` n `240`; crypto_major avg `-0.0909` n `8`; equity avg `0.0941` n `196`; fx avg `-0.0012` n `6`; index avg `0.0098` n `27`; metal avg `0.0232` n `21`; unknown avg `39.2836` n `1350`
- 4h: commodity avg `0.0602` n `13`; crypto_alt avg `0.5159` n `240`; crypto_major avg `0.2833` n `8`; equity avg `0.9053` n `196`; fx avg `-0.0108` n `6`; index avg `0.1298` n `27`; metal avg `0.2073` n `21`; unknown avg `47.4559` n `1166`
- 24h: commodity avg `-0.7639` n `13`; crypto_alt avg `-0.8532` n `240`; crypto_major avg `-1.9333` n `8`; equity avg `1.4309` n `196`; fx avg `-0.0782` n `6`; index avg `0.2142` n `27`; metal avg `0.3378` n `21`; unknown avg `2.3983` n `1104`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1357`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
