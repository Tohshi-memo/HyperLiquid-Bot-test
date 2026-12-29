# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T15:52:33.098798+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0322` n `13`; crypto_alt avg `-0.2133` n `240`; crypto_major avg `-0.071` n `8`; equity avg `-0.1888` n `206`; fx avg `-0.0215` n `6`; index avg `-0.0146` n `27`; metal avg `-0.0164` n `21`; unknown avg `0.7793` n `1410`
- 1h: commodity avg `-0.0058` n `13`; crypto_alt avg `-0.5101` n `240`; crypto_major avg `-0.4203` n `8`; equity avg `-0.3293` n `206`; fx avg `-0.0086` n `6`; index avg `-0.0263` n `27`; metal avg `-0.1835` n `21`; unknown avg `0.1804` n `1380`
- 4h: commodity avg `0.0285` n `13`; crypto_alt avg `-0.3779` n `240`; crypto_major avg `-0.1328` n `8`; equity avg `-0.1493` n `206`; fx avg `-0.0478` n `6`; index avg `-0.0295` n `27`; metal avg `-0.413` n `21`; unknown avg `1.1452` n `1364`
- 24h: commodity avg `0.1452` n `13`; crypto_alt avg `0.7606` n `240`; crypto_major avg `-0.5905` n `8`; equity avg `0.6476` n `206`; fx avg `-0.083` n `6`; index avg `0.037` n `27`; metal avg `0.0096` n `21`; unknown avg `1.2201` n `1098`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.134`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1315`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1269`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0894`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
