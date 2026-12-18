# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T11:22:30.496885+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.039` n `13`; crypto_alt avg `-0.2469` n `240`; crypto_major avg `-0.0922` n `8`; equity avg `0.0616` n `170`; fx avg `-0.0203` n `6`; index avg `0.0063` n `27`; metal avg `-0.013` n `21`; unknown avg `-0.188` n `1281`
- 1h: commodity avg `0.0126` n `13`; crypto_alt avg `0.1563` n `240`; crypto_major avg `0.7195` n `8`; equity avg `0.0604` n `170`; fx avg `-0.009` n `6`; index avg `-0.0139` n `27`; metal avg `0.0379` n `21`; unknown avg `0.2821` n `1261`
- 4h: commodity avg `-0.1275` n `13`; crypto_alt avg `-0.5107` n `240`; crypto_major avg `-0.0605` n `8`; equity avg `0.6188` n `170`; fx avg `0.0341` n `6`; index avg `0.0465` n `27`; metal avg `-0.1489` n `21`; unknown avg `0.6172` n `1167`
- 24h: commodity avg `-0.3639` n `13`; crypto_alt avg `0.4443` n `240`; crypto_major avg `-1.2054` n `8`; equity avg `1.053` n `170`; fx avg `0.0021` n `6`; index avg `0.1632` n `27`; metal avg `-0.1757` n `21`; unknown avg `280.4318` n `1110`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1269`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
