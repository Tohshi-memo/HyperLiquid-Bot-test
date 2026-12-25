# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T06:22:32.465625+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0044` n `13`; crypto_alt avg `-0.0972` n `240`; crypto_major avg `-0.0337` n `8`; equity avg `0.0007` n `198`; fx avg `0.0025` n `6`; index avg `-0.0022` n `27`; metal avg `-0.0013` n `21`; unknown avg `1.4265` n `1368`
- 1h: commodity avg `-0.0014` n `13`; crypto_alt avg `0.2002` n `240`; crypto_major avg `0.3562` n `8`; equity avg `0.0382` n `198`; fx avg `0.0077` n `6`; index avg `-0.0064` n `27`; metal avg `-0.0089` n `21`; unknown avg `4.0362` n `1326`
- 4h: commodity avg `-0.0443` n `13`; crypto_alt avg `0.3058` n `240`; crypto_major avg `0.4132` n `8`; equity avg `-0.135` n `198`; fx avg `0.0107` n `6`; index avg `-0.0191` n `27`; metal avg `0.0025` n `21`; unknown avg `2.0781` n `1312`
- 24h: commodity avg `-0.3905` n `13`; crypto_alt avg `2.0073` n `240`; crypto_major avg `2.1383` n `8`; equity avg `0.5533` n `198`; fx avg `0.0398` n `6`; index avg `-0.0169` n `27`; metal avg `-0.1756` n `21`; unknown avg `0.6821` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0674`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0582`, n `668`, weak_sample_signal
