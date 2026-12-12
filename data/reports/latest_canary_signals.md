# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T22:07:39.905611+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.031` n `13`; crypto_alt avg `-0.1066` n `240`; crypto_major avg `-0.0518` n `8`; equity avg `-0.0027` n `169`; fx avg `0.0005` n `6`; index avg `-0.0002` n `27`; metal avg `0.0008` n `21`; unknown avg `-0.0142` n `1256`
- 1h: commodity avg `0.0424` n `13`; crypto_alt avg `-0.0456` n `240`; crypto_major avg `0.1315` n `8`; equity avg `0.0048` n `169`; fx avg `-0.0003` n `6`; index avg `0.0026` n `27`; metal avg `0.0019` n `21`; unknown avg `0.11` n `1258`
- 4h: commodity avg `0.0411` n `13`; crypto_alt avg `-0.1703` n `240`; crypto_major avg `0.0356` n `8`; equity avg `0.0174` n `169`; fx avg `0.0075` n `6`; index avg `0.0028` n `27`; metal avg `0.0085` n `21`; unknown avg `4.0597` n `1182`
- 24h: commodity avg `0.0586` n `13`; crypto_alt avg `0.0607` n `240`; crypto_major avg `1.3295` n `8`; equity avg `0.3966` n `169`; fx avg `0.0044` n `6`; index avg `-0.0045` n `27`; metal avg `0.0113` n `21`; unknown avg `1.6449` n `1105`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1595`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
