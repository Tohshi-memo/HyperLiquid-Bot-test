# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T19:37:50.639546+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.11` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.0279` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0002` n `13`; crypto_alt avg `-0.0821` n `240`; crypto_major avg `0.1247` n `8`; equity avg `-0.0382` n `212`; fx avg `0.0009` n `6`; index avg `-0.0119` n `27`; metal avg `0.0016` n `21`; unknown avg `2.2904` n `1502`
- 1h: commodity avg `-0.0059` n `13`; crypto_alt avg `0.1044` n `240`; crypto_major avg `0.3228` n `8`; equity avg `0.0176` n `212`; fx avg `-0.0066` n `6`; index avg `-0.0137` n `27`; metal avg `-0.0658` n `21`; unknown avg `5.2532` n `1476`
- 4h: commodity avg `0.0739` n `13`; crypto_alt avg `-0.8071` n `240`; crypto_major avg `-1.125` n `8`; equity avg `-0.4872` n `212`; fx avg `-0.0349` n `6`; index avg `-0.0971` n `27`; metal avg `-0.1612` n `21`; unknown avg `3.4817` n `1456`
- 24h: commodity avg `1.245` n `13`; crypto_alt avg `0.8655` n `240`; crypto_major avg `2.2069` n `8`; equity avg `-0.857` n `212`; fx avg `-0.1277` n `6`; index avg `-0.1265` n `27`; metal avg `1.3596` n `21`; unknown avg `3.752` n `1077`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1483`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1419`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1367`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1367`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1198`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1118`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1023`, n `668`, weak_sample_signal
