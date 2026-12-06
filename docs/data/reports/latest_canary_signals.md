# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T11:44:16.231444+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.514` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0005` n `13`; crypto_alt avg `0.4227` n `240`; crypto_major avg `0.2975` n `8`; equity avg `-0.0506` n `169`; fx avg `-0.0013` n `6`; index avg `0.0046` n `27`; metal avg `-0.0008` n `21`; unknown avg `0.0315` n `1267`
- 1h: commodity avg `-0.0102` n `13`; crypto_alt avg `0.6611` n `240`; crypto_major avg `0.3768` n `8`; equity avg `0.1794` n `169`; fx avg `-0.014` n `6`; index avg `0.0309` n `27`; metal avg `0.0141` n `21`; unknown avg `-0.1083` n `1253`
- 4h: commodity avg `-0.0001` n `13`; crypto_alt avg `2.0212` n `240`; crypto_major avg `1.5486` n `8`; equity avg `0.4133` n `169`; fx avg `-0.0344` n `6`; index avg `0.0404` n `27`; metal avg `0.0346` n `21`; unknown avg `0.186` n `1153`
- 24h: commodity avg `0.0298` n `13`; crypto_alt avg `3.3263` n `240`; crypto_major avg `2.7564` n `8`; equity avg `0.5523` n `169`; fx avg `0.0394` n `6`; index avg `-0.0398` n `27`; metal avg `0.0292` n `21`; unknown avg `230.1437` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1357`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
