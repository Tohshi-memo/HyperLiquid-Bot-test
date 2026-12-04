# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T16:22:29.317787+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.713` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.7856` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.1367` n `13`; crypto_alt avg `0.0954` n `240`; crypto_major avg `-0.0552` n `8`; equity avg `0.5081` n `169`; fx avg `0.0016` n `6`; index avg `0.0399` n `27`; metal avg `0.0186` n `21`; unknown avg `0.1036` n `1255`
- 1h: commodity avg `0.0864` n `13`; crypto_alt avg `-0.3483` n `240`; crypto_major avg `-0.0385` n `8`; equity avg `1.1304` n `169`; fx avg `0.0302` n `6`; index avg `0.0801` n `27`; metal avg `0.1989` n `21`; unknown avg `3.3944` n `1239`
- 4h: commodity avg `-0.0521` n `13`; crypto_alt avg `-1.976` n `240`; crypto_major avg `-1.8149` n `8`; equity avg `-0.4945` n `169`; fx avg `0.0482` n `6`; index avg `-0.0293` n `27`; metal avg `0.8981` n `21`; unknown avg `9.2641` n `1239`
- 24h: commodity avg `-0.9131` n `13`; crypto_alt avg `-4.4476` n `240`; crypto_major avg `-4.7511` n `8`; equity avg `-3.2926` n `169`; fx avg `0.0123` n `6`; index avg `-0.3775` n `27`; metal avg `-0.0256` n `21`; unknown avg `155.7458` n `1101`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0878`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
