# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T00:22:29.175259+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0106` n `13`; crypto_alt avg `0.1035` n `240`; crypto_major avg `0.1927` n `8`; equity avg `-0.0832` n `169`; fx avg `0.0017` n `6`; index avg `-0.0421` n `27`; metal avg `-0.0189` n `21`; unknown avg `-0.0734` n `1259`
- 1h: commodity avg `0.0304` n `13`; crypto_alt avg `0.366` n `240`; crypto_major avg `0.6163` n `8`; equity avg `-0.1437` n `169`; fx avg `0.0093` n `6`; index avg `-0.0155` n `27`; metal avg `0.1747` n `21`; unknown avg `261.5115` n `1241`
- 4h: commodity avg `-0.1127` n `13`; crypto_alt avg `-0.1791` n `240`; crypto_major avg `-0.351` n `8`; equity avg `-0.7068` n `169`; fx avg `-0.0675` n `6`; index avg `-0.0717` n `27`; metal avg `0.2732` n `21`; unknown avg `0.8118` n `1195`
- 24h: commodity avg `-0.056` n `13`; crypto_alt avg `4.1575` n `240`; crypto_major avg `6.5145` n `8`; equity avg `1.4284` n `169`; fx avg `-0.0282` n `6`; index avg `0.2246` n `27`; metal avg `0.4328` n `21`; unknown avg `82.7045` n `1033`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1762`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1547`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.146`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
