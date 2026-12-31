# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T20:37:52.467341+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.33` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0046` n `13`; crypto_alt avg `-0.0124` n `240`; crypto_major avg `-0.0208` n `8`; equity avg `-0.0349` n `212`; fx avg `0.003` n `6`; index avg `-0.0057` n `27`; metal avg `-0.0307` n `21`; unknown avg `15.7483` n `1506`
- 1h: commodity avg `-0.011` n `13`; crypto_alt avg `0.039` n `240`; crypto_major avg `-0.0239` n `8`; equity avg `0.5689` n `212`; fx avg `0.0018` n `6`; index avg `0.0518` n `27`; metal avg `-0.006` n `21`; unknown avg `17.5539` n `1456`
- 4h: commodity avg `0.0443` n `13`; crypto_alt avg `0.1661` n `240`; crypto_major avg `0.3512` n `8`; equity avg `0.4484` n `212`; fx avg `-0.0044` n `6`; index avg `0.0028` n `27`; metal avg `-0.0258` n `21`; unknown avg `14.6855` n `1458`
- 24h: commodity avg `1.0802` n `13`; crypto_alt avg `0.5061` n `240`; crypto_major avg `1.8562` n `8`; equity avg `-0.8553` n `212`; fx avg `-0.1212` n `6`; index avg `-0.1308` n `27`; metal avg `1.3252` n `21`; unknown avg `3.4188` n `1077`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1536`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1466`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1424`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1406`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1317`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
