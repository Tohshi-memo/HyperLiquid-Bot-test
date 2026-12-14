# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T02:22:27.335066+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0174` n `13`; crypto_alt avg `0.8078` n `240`; crypto_major avg `1.1092` n `8`; equity avg `0.5003` n `169`; fx avg `0.0107` n `6`; index avg `0.0465` n `27`; metal avg `0.177` n `21`; unknown avg `2.6139` n `1273`
- 1h: commodity avg `-0.0647` n `13`; crypto_alt avg `0.3071` n `240`; crypto_major avg `0.1742` n `8`; equity avg `-0.5605` n `169`; fx avg `-0.0069` n `6`; index avg `-0.054` n `27`; metal avg `-0.1372` n `21`; unknown avg `3.071` n `1259`
- 4h: commodity avg `0.1127` n `13`; crypto_alt avg `0.8601` n `240`; crypto_major avg `0.5233` n `8`; equity avg `-0.2862` n `169`; fx avg `-0.0898` n `6`; index avg `0.0035` n `27`; metal avg `-0.1293` n `21`; unknown avg `0.264` n `1215`
- 24h: commodity avg `0.117` n `13`; crypto_alt avg `0.1286` n `240`; crypto_major avg `0.6314` n `8`; equity avg `-0.2385` n `169`; fx avg `-0.0752` n `6`; index avg `0.0246` n `27`; metal avg `-0.1172` n `21`; unknown avg `0.3598` n `1036`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.156`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1432`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1277`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
