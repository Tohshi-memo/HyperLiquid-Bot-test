# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T08:52:36.083114+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0656` n `13`; crypto_alt avg `0.0191` n `240`; crypto_major avg `0.012` n `8`; equity avg `0.0564` n `206`; fx avg `-0.0026` n `6`; index avg `0.0059` n `27`; metal avg `0.0086` n `21`; unknown avg `0.2541` n `1506`
- 1h: commodity avg `-0.0031` n `13`; crypto_alt avg `0.2581` n `240`; crypto_major avg `0.313` n `8`; equity avg `-0.0041` n `206`; fx avg `-0.0522` n `6`; index avg `-0.0193` n `27`; metal avg `-0.0432` n `21`; unknown avg `2.0226` n `1444`
- 4h: commodity avg `-0.1546` n `13`; crypto_alt avg `1.6146` n `240`; crypto_major avg `1.3206` n `8`; equity avg `0.285` n `206`; fx avg `-0.0889` n `6`; index avg `-0.013` n `27`; metal avg `0.0833` n `21`; unknown avg `117.7695` n `1402`
- 24h: commodity avg `-0.8851` n `13`; crypto_alt avg `1.3087` n `240`; crypto_major avg `-0.5195` n `8`; equity avg `-1.3931` n `206`; fx avg `-0.2103` n `6`; index avg `-0.1096` n `27`; metal avg `-0.7558` n `21`; unknown avg `1.2335` n `1071`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1685`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1576`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
