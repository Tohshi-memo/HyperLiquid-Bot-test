# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T23:22:48.941752+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0018` n `13`; crypto_alt avg `0.0659` n `240`; crypto_major avg `-0.0345` n `8`; equity avg `0.0094` n `206`; fx avg `0.0` n `6`; index avg `-0.0008` n `27`; metal avg `0.0017` n `21`; unknown avg `-0.2993` n `1371`
- 1h: commodity avg `0.0019` n `13`; crypto_alt avg `0.2712` n `240`; crypto_major avg `0.2478` n `8`; equity avg `0.1426` n `206`; fx avg `0.0076` n `6`; index avg `0.0021` n `27`; metal avg `0.0064` n `21`; unknown avg `-0.3392` n `1351`
- 4h: commodity avg `-0.0068` n `13`; crypto_alt avg `-0.1329` n `240`; crypto_major avg `-0.4432` n `8`; equity avg `0.3189` n `206`; fx avg `-0.0033` n `6`; index avg `0.0011` n `27`; metal avg `-0.0023` n `21`; unknown avg `46.5977` n `1243`
- 24h: commodity avg `-0.0563` n `13`; crypto_alt avg `-0.8128` n `240`; crypto_major avg `-1.2873` n `8`; equity avg `0.2087` n `203`; fx avg `0.018` n `6`; index avg `-0.015` n `27`; metal avg `-0.0267` n `21`; unknown avg `101.9312` n `1077`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1149`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
