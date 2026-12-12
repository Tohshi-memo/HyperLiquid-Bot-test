# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T19:37:26.774378+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0093` n `13`; crypto_alt avg `0.014` n `240`; crypto_major avg `0.0069` n `8`; equity avg `-0.0226` n `169`; fx avg `-0.0008` n `6`; index avg `-0.0006` n `27`; metal avg `0.0008` n `21`; unknown avg `-0.0628` n `1278`
- 1h: commodity avg `0.0103` n `13`; crypto_alt avg `0.0286` n `240`; crypto_major avg `0.1616` n `8`; equity avg `-0.05` n `169`; fx avg `0.0059` n `6`; index avg `-0.0028` n `27`; metal avg `0.0054` n `21`; unknown avg `0.1819` n `1256`
- 4h: commodity avg `0.022` n `13`; crypto_alt avg `-0.0613` n `240`; crypto_major avg `-0.5922` n `8`; equity avg `-0.046` n `169`; fx avg `0.0045` n `6`; index avg `-0.01` n `27`; metal avg `0.0109` n `21`; unknown avg `123.7769` n `1212`
- 24h: commodity avg `-0.1063` n `13`; crypto_alt avg `-0.0449` n `240`; crypto_major avg `1.4578` n `8`; equity avg `0.4869` n `169`; fx avg `-0.0047` n `6`; index avg `-0.0142` n `27`; metal avg `0.1204` n `21`; unknown avg `0.9666` n `1069`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1619`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1376`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
