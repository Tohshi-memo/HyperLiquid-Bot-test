# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T07:52:54.189338+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0264` n `13`; crypto_alt avg `0.0894` n `240`; crypto_major avg `0.0588` n `8`; equity avg `-0.0354` n `206`; fx avg `0.0025` n `6`; index avg `-0.0096` n `27`; metal avg `-0.0091` n `21`; unknown avg `6.9808` n `1510`
- 1h: commodity avg `-0.0215` n `13`; crypto_alt avg `0.5453` n `240`; crypto_major avg `-0.0521` n `8`; equity avg `-0.124` n `206`; fx avg `-0.0147` n `6`; index avg `-0.0168` n `27`; metal avg `-0.0894` n `21`; unknown avg `4.8937` n `1476`
- 4h: commodity avg `-0.2759` n `13`; crypto_alt avg `1.9839` n `240`; crypto_major avg `1.0277` n `8`; equity avg `0.2605` n `206`; fx avg `-0.0723` n `6`; index avg `0.0133` n `27`; metal avg `0.1422` n `21`; unknown avg `4.6128` n `1418`
- 24h: commodity avg `-0.7786` n `13`; crypto_alt avg `1.3094` n `240`; crypto_major avg `-0.7599` n `8`; equity avg `-1.3472` n `206`; fx avg `-0.124` n `6`; index avg `-0.0976` n `27`; metal avg `-0.5224` n `21`; unknown avg `1.1684` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1637`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1518`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1386`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
