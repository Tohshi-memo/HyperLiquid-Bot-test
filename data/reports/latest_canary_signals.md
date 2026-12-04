# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T06:52:28.527242+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0238` n `13`; crypto_alt avg `-0.0984` n `240`; crypto_major avg `-0.6792` n `8`; equity avg `-0.0864` n `169`; fx avg `-0.012` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0424` n `21`; unknown avg `0.8576` n `1267`
- 1h: commodity avg `0.0619` n `13`; crypto_alt avg `0.371` n `240`; crypto_major avg `0.1464` n `8`; equity avg `0.4574` n `169`; fx avg `0.0386` n `6`; index avg `0.0381` n `27`; metal avg `0.0168` n `21`; unknown avg `4.1205` n `1233`
- 4h: commodity avg `-0.021` n `13`; crypto_alt avg `0.0356` n `240`; crypto_major avg `-0.8234` n `8`; equity avg `-1.5796` n `169`; fx avg `0.0175` n `6`; index avg `-0.2272` n `27`; metal avg `-0.514` n `21`; unknown avg `4.9353` n `1219`
- 24h: commodity avg `-0.4196` n `13`; crypto_alt avg `-1.4795` n `240`; crypto_major avg `-2.856` n `8`; equity avg `-2.2325` n `169`; fx avg `-0.0708` n `6`; index avg `-0.3685` n `27`; metal avg `-0.9469` n `21`; unknown avg `419.6925` n `1008`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0633`, n `668`, weak_sample_signal
