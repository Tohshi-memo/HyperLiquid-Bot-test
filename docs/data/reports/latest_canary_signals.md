# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T08:07:31.791617+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0251` n `13`; crypto_alt avg `-0.0558` n `240`; crypto_major avg `0.0117` n `8`; equity avg `-0.0756` n `206`; fx avg `0.0179` n `6`; index avg `-0.0255` n `27`; metal avg `0.0554` n `21`; unknown avg `4.5608` n `1444`
- 1h: commodity avg `0.0998` n `13`; crypto_alt avg `0.5324` n `240`; crypto_major avg `0.0531` n `8`; equity avg `-0.0814` n `206`; fx avg `0.0169` n `6`; index avg `-0.0264` n `27`; metal avg `-0.0157` n `21`; unknown avg `72.9578` n `1436`
- 4h: commodity avg `-0.1922` n `13`; crypto_alt avg `2.0124` n `240`; crypto_major avg `1.3239` n `8`; equity avg `0.2809` n `206`; fx avg `-0.0574` n `6`; index avg `-0.0081` n `27`; metal avg `0.2237` n `21`; unknown avg `5.4878` n `1394`
- 24h: commodity avg `-0.742` n `13`; crypto_alt avg `1.6204` n `240`; crypto_major avg `-0.2143` n `8`; equity avg `-1.3295` n `206`; fx avg `-0.11` n `6`; index avg `-0.1152` n `27`; metal avg `-0.4627` n `21`; unknown avg `1.2478` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1653`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1537`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1393`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1315`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1122`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
