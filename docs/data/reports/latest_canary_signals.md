# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T04:52:27.764404+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.75` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0135` n `13`; crypto_alt avg `-0.0032` n `240`; crypto_major avg `0.0015` n `8`; equity avg `0.0374` n `212`; fx avg `0.0005` n `6`; index avg `0.0061` n `27`; metal avg `0.0083` n `21`; unknown avg `-0.0403` n `1507`
- 1h: commodity avg `-0.0143` n `13`; crypto_alt avg `-0.2043` n `240`; crypto_major avg `-0.1212` n `8`; equity avg `0.0903` n `212`; fx avg `-0.0127` n `6`; index avg `0.009` n `27`; metal avg `0.0051` n `21`; unknown avg `2.8395` n `1465`
- 4h: commodity avg `-0.0069` n `13`; crypto_alt avg `0.2861` n `240`; crypto_major avg `0.07` n `8`; equity avg `0.3089` n `212`; fx avg `0.0136` n `6`; index avg `0.0365` n `27`; metal avg `-0.0053` n `21`; unknown avg `138.2181` n `1461`
- 24h: commodity avg `0.3699` n `13`; crypto_alt avg `-2.5923` n `240`; crypto_major avg `-2.7202` n `8`; equity avg `-1.2072` n `212`; fx avg `-0.0093` n `6`; index avg `-0.1371` n `27`; metal avg `-0.1922` n `21`; unknown avg `0.2036` n `1069`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1456`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1413`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.141`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1307`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1252`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
