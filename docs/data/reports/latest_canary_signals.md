# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T22:07:29.967474+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0331` n `13`; crypto_alt avg `0.0566` n `240`; crypto_major avg `-0.2403` n `8`; equity avg `-0.1612` n `169`; fx avg `0.0075` n `6`; index avg `-0.0171` n `27`; metal avg `-0.0188` n `21`; unknown avg `0.6033` n `1258`
- 1h: commodity avg `0.0532` n `13`; crypto_alt avg `-0.0734` n `240`; crypto_major avg `-0.4656` n `8`; equity avg `-0.1817` n `169`; fx avg `-0.0023` n `6`; index avg `-0.0279` n `27`; metal avg `-0.013` n `21`; unknown avg `1.5064` n `1244`
- 4h: commodity avg `0.115` n `13`; crypto_alt avg `-0.2517` n `240`; crypto_major avg `-1.0089` n `8`; equity avg `-1.6515` n `169`; fx avg `-0.0336` n `6`; index avg `-0.2078` n `27`; metal avg `-0.2391` n `21`; unknown avg `0.5856` n `1216`
- 24h: commodity avg `-0.2253` n `13`; crypto_alt avg `-0.811` n `240`; crypto_major avg `-1.1479` n `8`; equity avg `-1.0615` n `169`; fx avg `0.2378` n `6`; index avg `-0.256` n `27`; metal avg `0.3724` n `21`; unknown avg `-0.0143` n `1129`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1463`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1219`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1177`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1096`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
