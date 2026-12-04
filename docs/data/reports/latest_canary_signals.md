# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T19:07:30.594630+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.8151` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-2.2867` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.9722` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0382` n `13`; crypto_alt avg `0.1271` n `240`; crypto_major avg `0.1809` n `8`; equity avg `-0.0196` n `169`; fx avg `-0.0004` n `6`; index avg `0.0004` n `27`; metal avg `0.0326` n `21`; unknown avg `0.1518` n `1249`
- 1h: commodity avg `0.1261` n `13`; crypto_alt avg `-0.0611` n `240`; crypto_major avg `-0.0737` n `8`; equity avg `0.2965` n `169`; fx avg `0.0042` n `6`; index avg `0.0311` n `27`; metal avg `0.0826` n `21`; unknown avg `-0.1318` n `1237`
- 4h: commodity avg `0.0465` n `13`; crypto_alt avg `-1.9335` n `240`; crypto_major avg `-1.9417` n `8`; equity avg `0.8734` n `169`; fx avg `0.0072` n `6`; index avg `0.0305` n `27`; metal avg `0.345` n `21`; unknown avg `45.3773` n `1227`
- 24h: commodity avg `-0.7289` n `13`; crypto_alt avg `-3.8616` n `240`; crypto_major avg `-3.8699` n `8`; equity avg `-3.0706` n `169`; fx avg `0.0001` n `6`; index avg `-0.3998` n `27`; metal avg `0.0162` n `21`; unknown avg `33.7277` n `1083`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1175`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
