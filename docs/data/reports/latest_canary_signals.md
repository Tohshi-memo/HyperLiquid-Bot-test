# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T03:22:45.458716+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0008` n `13`; crypto_alt avg `0.0507` n `240`; crypto_major avg `0.007` n `8`; equity avg `-0.0395` n `198`; fx avg `0.0013` n `6`; index avg `-0.0066` n `27`; metal avg `-0.0055` n `21`; unknown avg `-0.2065` n `1368`
- 1h: commodity avg `-0.032` n `13`; crypto_alt avg `-0.1633` n `240`; crypto_major avg `-0.2148` n `8`; equity avg `-0.1842` n `198`; fx avg `0.0001` n `6`; index avg `-0.0115` n `27`; metal avg `-0.0141` n `21`; unknown avg `4.2099` n `1348`
- 4h: commodity avg `-0.0603` n `13`; crypto_alt avg `-0.0386` n `240`; crypto_major avg `0.325` n `8`; equity avg `-0.1944` n `198`; fx avg `-0.018` n `6`; index avg `-0.0133` n `27`; metal avg `-0.0161` n `21`; unknown avg `5.2577` n `1334`
- 24h: commodity avg `-0.5351` n `13`; crypto_alt avg `2.1347` n `240`; crypto_major avg `2.7265` n `8`; equity avg `0.5605` n `197`; fx avg `0.0237` n `6`; index avg `0.0023` n `27`; metal avg `0.1477` n `21`; unknown avg `0.4179` n `1090`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1356`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1149`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.057`, n `668`, weak_sample_signal
