# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T07:52:32.033883+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0005` n `13`; crypto_alt avg `0.3701` n `240`; crypto_major avg `0.4427` n `8`; equity avg `0.1184` n `198`; fx avg `-0.0007` n `6`; index avg `0.0078` n `27`; metal avg `0.0148` n `21`; unknown avg `4.9984` n `1368`
- 1h: commodity avg `0.0314` n `13`; crypto_alt avg `0.4479` n `240`; crypto_major avg `0.2103` n `8`; equity avg `-0.0297` n `198`; fx avg `0.0024` n `6`; index avg `-0.0148` n `27`; metal avg `0.0163` n `21`; unknown avg `18.9913` n `1344`
- 4h: commodity avg `0.0345` n `13`; crypto_alt avg `0.6037` n `240`; crypto_major avg `0.5808` n `8`; equity avg `-0.0136` n `198`; fx avg `0.0042` n `6`; index avg `-0.0227` n `27`; metal avg `0.0308` n `21`; unknown avg `18.7748` n `1310`
- 24h: commodity avg `-0.3446` n `13`; crypto_alt avg `2.1163` n `240`; crypto_major avg `2.2891` n `8`; equity avg `0.3592` n `198`; fx avg `0.0114` n `6`; index avg `-0.0288` n `27`; metal avg `-0.0873` n `21`; unknown avg `179.1152` n `1128`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1281`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
