# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T14:07:31.935082+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0134` n `13`; crypto_alt avg `0.0778` n `240`; crypto_major avg `0.1405` n `8`; equity avg `0.01` n `198`; fx avg `-0.0007` n `6`; index avg `-0.0019` n `27`; metal avg `0.0041` n `21`; unknown avg `-0.4652` n `1356`
- 1h: commodity avg `0.058` n `13`; crypto_alt avg `-0.1672` n `240`; crypto_major avg `-0.0003` n `8`; equity avg `-0.0118` n `198`; fx avg `-0.0082` n `6`; index avg `-0.0044` n `27`; metal avg `-0.0091` n `21`; unknown avg `30.2317` n `1354`
- 4h: commodity avg `0.2584` n `13`; crypto_alt avg `-0.7776` n `240`; crypto_major avg `-0.4825` n `8`; equity avg `0.0558` n `198`; fx avg `-0.0367` n `6`; index avg `0.0091` n `27`; metal avg `0.0156` n `21`; unknown avg `1.1988` n `1340`
- 24h: commodity avg `0.0618` n `13`; crypto_alt avg `0.6994` n `240`; crypto_major avg `1.508` n `8`; equity avg `0.1577` n `198`; fx avg `-0.0248` n `6`; index avg `-0.0422` n `27`; metal avg `0.0485` n `21`; unknown avg `0.7037` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1151`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0659`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0559`, n `668`, weak_sample_signal
