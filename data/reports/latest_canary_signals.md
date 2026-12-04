# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T04:07:29.739451+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0079` n `13`; crypto_alt avg `-0.2026` n `240`; crypto_major avg `-0.5109` n `8`; equity avg `-0.172` n `169`; fx avg `-0.0272` n `6`; index avg `-0.0285` n `27`; metal avg `-0.0099` n `21`; unknown avg `-0.0472` n `1235`
- 1h: commodity avg `-0.0224` n `13`; crypto_alt avg `-0.2916` n `240`; crypto_major avg `-0.9157` n `8`; equity avg `-1.0454` n `169`; fx avg `-0.0114` n `6`; index avg `-0.1511` n `27`; metal avg `-0.1147` n `21`; unknown avg `1.3838` n `1241`
- 4h: commodity avg `-0.1455` n `13`; crypto_alt avg `-1.021` n `240`; crypto_major avg `-1.3079` n `8`; equity avg `-2.7797` n `169`; fx avg `-0.0311` n `6`; index avg `-0.3441` n `27`; metal avg `-0.4203` n `21`; unknown avg `10.1578` n `1231`
- 24h: commodity avg `-0.4579` n `13`; crypto_alt avg `-4.067` n `240`; crypto_major avg `-5.744` n `8`; equity avg `-1.6386` n `169`; fx avg `-0.0617` n `6`; index avg `-0.3163` n `27`; metal avg `-0.3952` n `21`; unknown avg `217.4396` n `1014`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0656`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
