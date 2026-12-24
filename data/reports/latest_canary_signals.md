# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T23:07:30.558735+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0035` n `13`; crypto_alt avg `0.0435` n `240`; crypto_major avg `-0.0102` n `8`; equity avg `0.0252` n `198`; fx avg `-0.0012` n `6`; index avg `0.0059` n `27`; metal avg `-0.0013` n `21`; unknown avg `-0.3363` n `1348`
- 1h: commodity avg `-0.0034` n `13`; crypto_alt avg `0.4635` n `240`; crypto_major avg `0.7027` n `8`; equity avg `0.1615` n `198`; fx avg `-0.0015` n `6`; index avg `0.0106` n `27`; metal avg `0.0104` n `21`; unknown avg `4.5789` n `1350`
- 4h: commodity avg `-0.0553` n `13`; crypto_alt avg `0.9285` n `240`; crypto_major avg `1.215` n `8`; equity avg `0.3176` n `198`; fx avg `-0.014` n `6`; index avg `0.0158` n `27`; metal avg `0.0096` n `21`; unknown avg `0.1964` n `1190`
- 24h: commodity avg `-0.618` n `13`; crypto_alt avg `2.2936` n `240`; crypto_major avg `2.78` n `8`; equity avg `0.5042` n `197`; fx avg `0.0672` n `6`; index avg `-0.0456` n `27`; metal avg `0.2674` n `21`; unknown avg `0.3537` n `1091`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1262`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0709`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0576`, n `668`, weak_sample_signal
