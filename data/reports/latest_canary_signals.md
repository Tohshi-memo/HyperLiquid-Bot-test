# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T09:52:25.776459+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.048` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0014` n `13`; crypto_alt avg `0.0929` n `240`; crypto_major avg `0.2125` n `8`; equity avg `0.0243` n `169`; fx avg `-0.0036` n `6`; index avg `0.0004` n `27`; metal avg `0.004` n `21`; unknown avg `-0.1742` n `1271`
- 1h: commodity avg `-0.0099` n `13`; crypto_alt avg `-0.7005` n `240`; crypto_major avg `-1.0694` n `8`; equity avg `-0.2709` n `169`; fx avg `-0.0` n `6`; index avg `-0.0214` n `27`; metal avg `0.0008` n `21`; unknown avg `39.4993` n `1253`
- 4h: commodity avg `0.0598` n `13`; crypto_alt avg `-0.1397` n `240`; crypto_major avg `-0.1035` n `8`; equity avg `-0.0283` n `169`; fx avg `0.0079` n `6`; index avg `0.0032` n `27`; metal avg `-0.0125` n `21`; unknown avg `2.5299` n `1199`
- 24h: commodity avg `-0.4185` n `13`; crypto_alt avg `-10.2358` n `240`; crypto_major avg `-9.8281` n `8`; equity avg `-1.0547` n `169`; fx avg `0.0043` n `6`; index avg `-0.0974` n `27`; metal avg `1.0492` n `21`; unknown avg `2.1082` n `1069`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
