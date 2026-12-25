# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T08:37:31.256056+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0107` n `13`; crypto_alt avg `0.0926` n `240`; crypto_major avg `0.1601` n `8`; equity avg `0.0334` n `198`; fx avg `0.0012` n `6`; index avg `-0.001` n `27`; metal avg `0.0016` n `21`; unknown avg `-0.2187` n `1368`
- 1h: commodity avg `0.0002` n `13`; crypto_alt avg `0.375` n `240`; crypto_major avg `0.3654` n `8`; equity avg `0.079` n `198`; fx avg `0.0144` n `6`; index avg `0.005` n `27`; metal avg `0.0132` n `21`; unknown avg `0.2963` n `1296`
- 4h: commodity avg `0.0696` n `13`; crypto_alt avg `0.6135` n `240`; crypto_major avg `0.6003` n `8`; equity avg `-0.0535` n `198`; fx avg `0.021` n `6`; index avg `-0.029` n `27`; metal avg `0.0217` n `21`; unknown avg `17.3956` n `1268`
- 24h: commodity avg `-0.2176` n `13`; crypto_alt avg `1.3879` n `240`; crypto_major avg `1.3083` n `8`; equity avg `0.2572` n `198`; fx avg `0.0483` n `6`; index avg `-0.0101` n `27`; metal avg `-0.0879` n `21`; unknown avg `183.1065` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1288`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0771`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0686`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
