# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T05:52:29.353649+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.063` n `13`; crypto_alt avg `-0.128` n `240`; crypto_major avg `-0.0513` n `8`; equity avg `0.0039` n `169`; fx avg `-0.0045` n `6`; index avg `0.0043` n `27`; metal avg `-0.0502` n `21`; unknown avg `62.6377` n `1272`
- 1h: commodity avg `0.0454` n `13`; crypto_alt avg `-0.0649` n `240`; crypto_major avg `-0.4423` n `8`; equity avg `-0.495` n `169`; fx avg `0.0158` n `6`; index avg `-0.0451` n `27`; metal avg `-0.1419` n `21`; unknown avg `27.9243` n `1258`
- 4h: commodity avg `0.1402` n `13`; crypto_alt avg `1.5664` n `240`; crypto_major avg `0.45` n `8`; equity avg `0.7507` n `169`; fx avg `-0.0019` n `6`; index avg `0.1252` n `27`; metal avg `0.3033` n `21`; unknown avg `0.8425` n `1248`
- 24h: commodity avg `-0.2617` n `13`; crypto_alt avg `2.0879` n `240`; crypto_major avg `2.5096` n `8`; equity avg `2.3861` n `169`; fx avg `0.0708` n `6`; index avg `0.1527` n `27`; metal avg `0.1593` n `21`; unknown avg `152.2519` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1303`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0593`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
