# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T07:37:37.084968+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0465` n `13`; crypto_alt avg `-0.1869` n `240`; crypto_major avg `-0.3697` n `8`; equity avg `0.1095` n `188`; fx avg `0.0054` n `6`; index avg `0.0107` n `27`; metal avg `0.0254` n `21`; unknown avg `0.8281` n `1376`
- 1h: commodity avg `-0.1899` n `13`; crypto_alt avg `0.3147` n `240`; crypto_major avg `0.2445` n `8`; equity avg `0.6581` n `188`; fx avg `0.0377` n `6`; index avg `0.0747` n `27`; metal avg `0.1555` n `21`; unknown avg `0.7025` n `1346`
- 4h: commodity avg `-0.2581` n `13`; crypto_alt avg `0.3654` n `240`; crypto_major avg `0.3426` n `8`; equity avg `0.6847` n `188`; fx avg `0.006` n `6`; index avg `0.0687` n `27`; metal avg `0.0284` n `21`; unknown avg `0.3522` n `1312`
- 24h: commodity avg `0.0531` n `13`; crypto_alt avg `2.069` n `240`; crypto_major avg `3.6328` n `8`; equity avg `-0.2616` n `188`; fx avg `0.0233` n `6`; index avg `0.0313` n `27`; metal avg `0.0182` n `21`; unknown avg `3.8662` n `1016`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1437`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0719`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0642`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0627`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0602`, n `668`, weak_sample_signal
