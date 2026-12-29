# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T02:52:31.735507+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.41` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0038` n `13`; crypto_alt avg `-0.1635` n `240`; crypto_major avg `-0.2915` n `8`; equity avg `-0.0877` n `206`; fx avg `0.003` n `6`; index avg `-0.0069` n `27`; metal avg `0.0182` n `21`; unknown avg `3.6832` n `1400`
- 1h: commodity avg `0.0492` n `13`; crypto_alt avg `0.1239` n `240`; crypto_major avg `-0.1619` n `8`; equity avg `-0.0524` n `206`; fx avg `-0.0097` n `6`; index avg `0.0174` n `27`; metal avg `0.0716` n `21`; unknown avg `5.5037` n `1376`
- 4h: commodity avg `0.2148` n `13`; crypto_alt avg `0.869` n `240`; crypto_major avg `0.3396` n `8`; equity avg `0.3003` n `206`; fx avg `-0.0599` n `6`; index avg `0.0318` n `27`; metal avg `0.2403` n `21`; unknown avg `-0.1564` n `1356`
- 24h: commodity avg `-0.4239` n `13`; crypto_alt avg `0.3055` n `240`; crypto_major avg `0.1475` n `8`; equity avg `0.2153` n `206`; fx avg `0.0337` n `6`; index avg `0.0933` n `27`; metal avg `0.2167` n `21`; unknown avg `4.35` n `944`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1228`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1197`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
