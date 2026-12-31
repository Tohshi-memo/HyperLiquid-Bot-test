# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T11:52:39.263663+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.06` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0093` n `13`; crypto_alt avg `0.1108` n `240`; crypto_major avg `-0.0299` n `8`; equity avg `-0.0544` n `209`; fx avg `-0.0123` n `6`; index avg `-0.0059` n `27`; metal avg `-0.0408` n `21`; unknown avg `-0.0451` n `1507`
- 1h: commodity avg `-0.0132` n `13`; crypto_alt avg `0.1811` n `240`; crypto_major avg `0.4391` n `8`; equity avg `-0.0134` n `209`; fx avg `-0.0279` n `6`; index avg `-0.0056` n `27`; metal avg `0.1317` n `21`; unknown avg `2.2192` n `1483`
- 4h: commodity avg `0.4089` n `13`; crypto_alt avg `-0.2703` n `240`; crypto_major avg `-0.0605` n `8`; equity avg `-0.0326` n `209`; fx avg `0.0773` n `6`; index avg `-0.0139` n `27`; metal avg `0.0031` n `21`; unknown avg `4.1747` n `1421`
- 24h: commodity avg `1.0108` n `13`; crypto_alt avg `1.7243` n `240`; crypto_major avg `3.1538` n `8`; equity avg `-1.5294` n `209`; fx avg `-0.0511` n `6`; index avg `-0.1941` n `27`; metal avg `1.1209` n `21`; unknown avg `16.6654` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.164`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1626`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1388`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1355`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1188`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
