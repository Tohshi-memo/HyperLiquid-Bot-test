# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T11:37:29.906520+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0185` n `13`; crypto_alt avg `-0.0365` n `240`; crypto_major avg `-0.1252` n `8`; equity avg `-0.1634` n `170`; fx avg `0.0001` n `6`; index avg `-0.0165` n `27`; metal avg `-0.0053` n `21`; unknown avg `0.2642` n `1280`
- 1h: commodity avg `0.1119` n `13`; crypto_alt avg `-0.1858` n `240`; crypto_major avg `0.1881` n `8`; equity avg `-0.0824` n `170`; fx avg `-0.0146` n `6`; index avg `-0.0154` n `27`; metal avg `-0.0418` n `21`; unknown avg `0.1312` n `1262`
- 4h: commodity avg `0.1644` n `13`; crypto_alt avg `0.5793` n `240`; crypto_major avg `0.7932` n `8`; equity avg `0.9139` n `170`; fx avg `0.0142` n `6`; index avg `0.1193` n `27`; metal avg `-0.0588` n `21`; unknown avg `0.315` n `1172`
- 24h: commodity avg `1.012` n `13`; crypto_alt avg `2.9774` n `240`; crypto_major avg `3.0021` n `8`; equity avg `4.2581` n `170`; fx avg `-0.1021` n `6`; index avg `0.3784` n `27`; metal avg `0.478` n `21`; unknown avg `2.6237` n `1101`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1687`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0539`, n `668`, weak_sample_signal
