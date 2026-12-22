# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T12:52:43.921148+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0812` n `13`; crypto_alt avg `-0.2546` n `240`; crypto_major avg `-0.3498` n `8`; equity avg `-0.1404` n `188`; fx avg `-0.0186` n `6`; index avg `-0.0157` n `27`; metal avg `-0.0689` n `21`; unknown avg `1.539` n `1362`
- 1h: commodity avg `0.0393` n `13`; crypto_alt avg `-0.5752` n `240`; crypto_major avg `-0.4353` n `8`; equity avg `-0.2079` n `188`; fx avg `-0.0093` n `6`; index avg `-0.0263` n `27`; metal avg `-0.072` n `21`; unknown avg `0.3993` n `1332`
- 4h: commodity avg `0.1867` n `13`; crypto_alt avg `-0.5885` n `240`; crypto_major avg `-0.1526` n `8`; equity avg `-0.3408` n `188`; fx avg `-0.0157` n `6`; index avg `-0.0696` n `27`; metal avg `-0.1772` n `21`; unknown avg `-0.215` n `1222`
- 24h: commodity avg `0.8246` n `13`; crypto_alt avg `-1.3672` n `240`; crypto_major avg `-0.5751` n `8`; equity avg `-2.7949` n `187`; fx avg `0.0513` n `6`; index avg `-0.3273` n `27`; metal avg `-0.5564` n `21`; unknown avg `0.1206` n `996`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0698`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
