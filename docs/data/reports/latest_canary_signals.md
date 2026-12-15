# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T00:22:30.255844+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.15` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.0661` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.6263` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.005` n `13`; crypto_alt avg `-0.4059` n `240`; crypto_major avg `-0.3742` n `8`; equity avg `-0.0346` n `169`; fx avg `0.0454` n `6`; index avg `-0.0046` n `27`; metal avg `0.0994` n `21`; unknown avg `0.4271` n `1279`
- 1h: commodity avg `-0.0905` n `13`; crypto_alt avg `-0.454` n `240`; crypto_major avg `-0.2986` n `8`; equity avg `-0.0533` n `169`; fx avg `0.0362` n `6`; index avg `-0.0356` n `27`; metal avg `0.0922` n `21`; unknown avg `0.3755` n `1251`
- 4h: commodity avg `-0.1442` n `13`; crypto_alt avg `-1.9517` n `240`; crypto_major avg `-2.0915` n `8`; equity avg `-0.4652` n `169`; fx avg `0.0292` n `6`; index avg `-0.0254` n `27`; metal avg `0.0585` n `21`; unknown avg `0.72` n `1203`
- 24h: commodity avg `-0.3179` n `13`; crypto_alt avg `-3.7042` n `240`; crypto_major avg `-4.0427` n `8`; equity avg `-1.8377` n `169`; fx avg `-0.0788` n `6`; index avg `-0.1699` n `27`; metal avg `-0.9223` n `21`; unknown avg `203.2354` n `985`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1425`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1233`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0986`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
