# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T19:22:36.755591+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.11` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.6529` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.5365` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.021` n `13`; crypto_alt avg `0.218` n `240`; crypto_major avg `0.1544` n `8`; equity avg `-0.0085` n `212`; fx avg `0.0006` n `6`; index avg `-0.0055` n `27`; metal avg `-0.0298` n `21`; unknown avg `2.574` n `1506`
- 1h: commodity avg `0.0277` n `13`; crypto_alt avg `0.1533` n `240`; crypto_major avg `0.098` n `8`; equity avg `0.1609` n `212`; fx avg `0.0022` n `6`; index avg `0.0106` n `27`; metal avg `-0.0934` n `21`; unknown avg `8.9505` n `1474`
- 4h: commodity avg `0.0885` n `13`; crypto_alt avg `-1.289` n `240`; crypto_major avg `-1.7778` n `8`; equity avg `-0.7902` n `212`; fx avg `-0.0216` n `6`; index avg `-0.1249` n `27`; metal avg `-0.2413` n `21`; unknown avg `5.3034` n `1458`
- 24h: commodity avg `1.2942` n `13`; crypto_alt avg `0.8362` n `240`; crypto_major avg `1.9557` n `8`; equity avg `-0.9567` n `212`; fx avg `-0.1415` n `6`; index avg `-0.1297` n `27`; metal avg `1.3048` n `21`; unknown avg `3.8976` n `1077`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1456`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1396`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1368`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1342`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1199`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1113`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1023`, n `668`, weak_sample_signal
