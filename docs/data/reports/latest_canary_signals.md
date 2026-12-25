# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T10:22:47.775111+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0028` n `13`; crypto_alt avg `0.0008` n `240`; crypto_major avg `0.1529` n `8`; equity avg `0.0621` n `198`; fx avg `-0.01` n `6`; index avg `0.0065` n `27`; metal avg `-0.002` n `21`; unknown avg `-0.3097` n `1366`
- 1h: commodity avg `-0.0201` n `13`; crypto_alt avg `0.2941` n `240`; crypto_major avg `0.3892` n `8`; equity avg `0.0424` n `198`; fx avg `-0.0217` n `6`; index avg `0.0074` n `27`; metal avg `0.0044` n `21`; unknown avg `-0.2189` n `1348`
- 4h: commodity avg `-0.0112` n `13`; crypto_alt avg `0.6268` n `240`; crypto_major avg `0.6321` n `8`; equity avg `-0.0935` n `198`; fx avg `-0.0119` n `6`; index avg `-0.0215` n `27`; metal avg `0.0195` n `21`; unknown avg `13.7955` n `1290`
- 24h: commodity avg `-0.3431` n `13`; crypto_alt avg `1.6588` n `240`; crypto_major avg `2.1947` n `8`; equity avg `0.0578` n `198`; fx avg `0.0338` n `6`; index avg `-0.0302` n `27`; metal avg `-0.0295` n `21`; unknown avg `0.6815` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0714`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0625`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0595`, n `668`, weak_sample_signal
