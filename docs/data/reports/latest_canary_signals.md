# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T19:07:30.980849+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.4657` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0888` n `13`; crypto_alt avg `-0.387` n `240`; crypto_major avg `-0.1731` n `8`; equity avg `-0.0158` n `206`; fx avg `0.0031` n `6`; index avg `-0.0041` n `27`; metal avg `0.0468` n `21`; unknown avg `4.4257` n `1481`
- 1h: commodity avg `-0.1293` n `13`; crypto_alt avg `-0.6836` n `240`; crypto_major avg `-0.2185` n `8`; equity avg `-0.0612` n `206`; fx avg `-0.0094` n `6`; index avg `-0.0176` n `27`; metal avg `0.1311` n `21`; unknown avg `2.3475` n `1483`
- 4h: commodity avg `-0.1718` n `13`; crypto_alt avg `-2.0331` n `240`; crypto_major avg `-1.6012` n `8`; equity avg `-1.1777` n `206`; fx avg `-0.0201` n `6`; index avg `-0.1355` n `27`; metal avg `-0.2176` n `21`; unknown avg `10.3295` n `1450`
- 24h: commodity avg `-0.7284` n `13`; crypto_alt avg `1.0886` n `240`; crypto_major avg `0.2795` n `8`; equity avg `-0.969` n `206`; fx avg `-0.075` n `6`; index avg `-0.1146` n `27`; metal avg `-0.1347` n `21`; unknown avg `2.2554` n `1166`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1912`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1773`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.133`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1304`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1239`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
