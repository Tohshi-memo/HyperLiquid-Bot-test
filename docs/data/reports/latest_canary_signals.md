# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T07:22:28.734882+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0192` n `13`; crypto_alt avg `-0.3243` n `240`; crypto_major avg `-0.5128` n `8`; equity avg `0.0125` n `169`; fx avg `-0.0078` n `6`; index avg `0.003` n `27`; metal avg `0.0004` n `21`; unknown avg `0.5736` n `1270`
- 1h: commodity avg `-0.0129` n `13`; crypto_alt avg `-0.456` n `240`; crypto_major avg `-0.7061` n `8`; equity avg `0.0943` n `169`; fx avg `-0.0` n `6`; index avg `-0.0034` n `27`; metal avg `0.0157` n `21`; unknown avg `-0.3438` n `1254`
- 4h: commodity avg `0.014` n `13`; crypto_alt avg `0.9791` n `240`; crypto_major avg `0.5571` n `8`; equity avg `0.964` n `169`; fx avg `0.0488` n `6`; index avg `0.1316` n `27`; metal avg `0.028` n `21`; unknown avg `0.0951` n `1220`
- 24h: commodity avg `-1.0567` n `13`; crypto_alt avg `0.1428` n `240`; crypto_major avg `-2.8861` n `8`; equity avg `3.2495` n `169`; fx avg `0.1193` n `6`; index avg `0.0583` n `27`; metal avg `-0.0422` n `21`; unknown avg `17.0534` n `1002`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1345`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1213`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
