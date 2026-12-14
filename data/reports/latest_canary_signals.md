# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T20:22:29.365476+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0623` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0204` n `13`; crypto_alt avg `-0.3144` n `240`; crypto_major avg `-0.4012` n `8`; equity avg `-0.2784` n `169`; fx avg `0.0025` n `6`; index avg `-0.0274` n `27`; metal avg `-0.0318` n `21`; unknown avg `0.2071` n `1273`
- 1h: commodity avg `-0.0782` n `13`; crypto_alt avg `-0.6388` n `240`; crypto_major avg `-0.6131` n `8`; equity avg `-0.3655` n `169`; fx avg `0.0057` n `6`; index avg `-0.0449` n `27`; metal avg `-0.0191` n `21`; unknown avg `0.0944` n `1253`
- 4h: commodity avg `-0.0043` n `13`; crypto_alt avg `-1.5392` n `240`; crypto_major avg `-1.2521` n `8`; equity avg `-1.5033` n `169`; fx avg `-0.0271` n `6`; index avg `-0.1898` n `27`; metal avg `-0.2104` n `21`; unknown avg `132.2675` n `1247`
- 24h: commodity avg `-0.1088` n `13`; crypto_alt avg `-2.0829` n `240`; crypto_major avg `-2.0101` n `8`; equity avg `-1.6072` n `169`; fx avg `-0.1178` n `6`; index avg `-0.1506` n `27`; metal avg `-0.9099` n `21`; unknown avg `-0.7181` n `1013`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1737`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1229`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1161`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
