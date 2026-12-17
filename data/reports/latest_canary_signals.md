# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T22:07:34.913395+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0702` n `13`; crypto_alt avg `-0.0222` n `240`; crypto_major avg `-0.2197` n `8`; equity avg `0.0646` n `170`; fx avg `-0.0007` n `6`; index avg `0.0184` n `27`; metal avg `-0.0128` n `21`; unknown avg `1.1871` n `1255`
- 1h: commodity avg `0.0237` n `13`; crypto_alt avg `-0.2106` n `240`; crypto_major avg `-0.7671` n `8`; equity avg `-0.7197` n `170`; fx avg `-0.0139` n `6`; index avg `-0.0469` n `27`; metal avg `-0.0409` n `21`; unknown avg `0.7887` n `1245`
- 4h: commodity avg `0.1082` n `13`; crypto_alt avg `-0.061` n `240`; crypto_major avg `-0.8213` n `8`; equity avg `-0.5721` n `170`; fx avg `0.0163` n `6`; index avg `-0.0175` n `27`; metal avg `-0.1072` n `21`; unknown avg `5.1293` n `1213`
- 24h: commodity avg `0.283` n `13`; crypto_alt avg `5.8409` n `240`; crypto_major avg `5.1451` n `8`; equity avg `4.0622` n `170`; fx avg `-0.1324` n `6`; index avg `0.4259` n `27`; metal avg `0.6678` n `21`; unknown avg `288.0392` n `1110`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1805`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1789`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.163`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1569`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
