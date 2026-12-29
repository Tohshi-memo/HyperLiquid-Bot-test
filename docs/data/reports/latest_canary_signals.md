# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T20:07:35.793411+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0137` n `13`; crypto_alt avg `0.3055` n `240`; crypto_major avg `0.3532` n `8`; equity avg `0.0673` n `206`; fx avg `0.0008` n `6`; index avg `0.0004` n `27`; metal avg `-0.0168` n `21`; unknown avg `10.0364` n `1448`
- 1h: commodity avg `-0.0165` n `13`; crypto_alt avg `0.1224` n `240`; crypto_major avg `0.2281` n `8`; equity avg `-0.0379` n `206`; fx avg `-0.0079` n `6`; index avg `0.0022` n `27`; metal avg `-0.0328` n `21`; unknown avg `2.9841` n `1438`
- 4h: commodity avg `-0.2984` n `13`; crypto_alt avg `-0.3614` n `240`; crypto_major avg `-0.835` n `8`; equity avg `-0.8339` n `206`; fx avg `-0.0854` n `6`; index avg `-0.0509` n `27`; metal avg `-0.2752` n `21`; unknown avg `21.9125` n `1336`
- 24h: commodity avg `-0.4274` n `13`; crypto_alt avg `0.446` n `240`; crypto_major avg `-1.7843` n `8`; equity avg `-0.9013` n `206`; fx avg `-0.193` n `6`; index avg `-0.0817` n `27`; metal avg `-0.2978` n `21`; unknown avg `1.1744` n `1116`

## Correlations

- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1387`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1246`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1221`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1186`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
