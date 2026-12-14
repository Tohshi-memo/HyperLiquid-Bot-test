# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T06:35:00.368683+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0318` n `13`; crypto_alt avg `-0.0311` n `240`; crypto_major avg `-0.0254` n `8`; equity avg `0.0341` n `169`; fx avg `0.0121` n `6`; index avg `0.0032` n `27`; metal avg `-0.0013` n `21`; unknown avg `-0.1339` n `1275`
- 1h: commodity avg `0.0631` n `13`; crypto_alt avg `0.3079` n `240`; crypto_major avg `0.6469` n `8`; equity avg `0.3463` n `169`; fx avg `-0.0086` n `6`; index avg `0.0118` n `27`; metal avg `-0.0028` n `21`; unknown avg `0.3247` n `1219`
- 4h: commodity avg `0.1259` n `13`; crypto_alt avg `0.0119` n `240`; crypto_major avg `-0.1605` n `8`; equity avg `-0.4526` n `169`; fx avg `0.0319` n `6`; index avg `-0.0584` n `27`; metal avg `-0.1847` n `21`; unknown avg `-0.0289` n `1203`
- 24h: commodity avg `0.2862` n `13`; crypto_alt avg `-0.3653` n `240`; crypto_major avg `-0.7901` n `8`; equity avg `-0.9446` n `169`; fx avg `-0.0254` n `6`; index avg `-0.0607` n `27`; metal avg `-0.3345` n `21`; unknown avg `837.5367` n `1022`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1584`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1301`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
