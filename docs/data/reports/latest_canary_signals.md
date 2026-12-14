# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T17:22:44.904430+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0535` n `13`; crypto_alt avg `-0.0964` n `240`; crypto_major avg `0.0441` n `8`; equity avg `-0.5188` n `169`; fx avg `-0.003` n `6`; index avg `-0.062` n `27`; metal avg `-0.063` n `21`; unknown avg `0.5455` n `1277`
- 1h: commodity avg `0.0353` n `13`; crypto_alt avg `-0.9278` n `240`; crypto_major avg `-0.8222` n `8`; equity avg `-1.5355` n `169`; fx avg `-0.0352` n `6`; index avg `-0.1937` n `27`; metal avg `-0.2049` n `21`; unknown avg `178.2863` n `1265`
- 4h: commodity avg `-0.0242` n `13`; crypto_alt avg `-0.9982` n `240`; crypto_major avg `-0.4117` n `8`; equity avg `-0.5034` n `169`; fx avg `-0.0812` n `6`; index avg `-0.0769` n `27`; metal avg `-0.4613` n `21`; unknown avg `-0.3199` n `1249`
- 24h: commodity avg `-0.0374` n `13`; crypto_alt avg `-1.1478` n `240`; crypto_major avg `-1.1025` n `8`; equity avg `-1.5504` n `169`; fx avg `-0.1017` n `6`; index avg `-0.1433` n `27`; metal avg `-0.8936` n `21`; unknown avg `1.3157` n `1019`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1734`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1222`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1096`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
