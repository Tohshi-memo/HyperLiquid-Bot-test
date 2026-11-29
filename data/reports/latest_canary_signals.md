# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T02:07:35.723378+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.003` n `13`; crypto_alt avg `0.215` n `239`; crypto_major avg `0.2097` n `8`; equity avg `0.1425` n `168`; fx avg `0.0048` n `6`; index avg `0.0196` n `27`; metal avg `0.0272` n `20`; unknown avg `0.1549` n `1250`
- 1h: commodity avg `0.0137` n `13`; crypto_alt avg `0.3203` n `239`; crypto_major avg `0.2709` n `8`; equity avg `0.1752` n `168`; fx avg `0.0069` n `6`; index avg `0.0204` n `27`; metal avg `0.0269` n `20`; unknown avg `0.6765` n `1256`
- 4h: commodity avg `-0.0655` n `13`; crypto_alt avg `0.2558` n `239`; crypto_major avg `0.1849` n `8`; equity avg `0.2639` n `168`; fx avg `0.0069` n `6`; index avg `0.0314` n `27`; metal avg `0.0245` n `20`; unknown avg `1.1234` n `1224`
- 24h: commodity avg `0.1292` n `13`; crypto_alt avg `-3.3943` n `239`; crypto_major avg `-1.6371` n `8`; equity avg `0.0203` n `168`; fx avg `0.0076` n `6`; index avg `-0.0141` n `27`; metal avg `0.0526` n `20`; unknown avg `1.1098` n `1063`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1638`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1475`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1299`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1269`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0629`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
