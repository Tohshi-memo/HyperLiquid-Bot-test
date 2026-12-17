# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T21:07:36.842891+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0009` n `13`; crypto_alt avg `0.0475` n `240`; crypto_major avg `0.1401` n `8`; equity avg `0.0808` n `170`; fx avg `-0.0053` n `6`; index avg `0.0053` n `27`; metal avg `-0.0308` n `21`; unknown avg `2.1821` n `1233`
- 1h: commodity avg `0.061` n `13`; crypto_alt avg `0.2823` n `240`; crypto_major avg `0.4207` n `8`; equity avg `-0.1156` n `170`; fx avg `-0.0039` n `6`; index avg `-0.0041` n `27`; metal avg `-0.0676` n `21`; unknown avg `6.2862` n `1233`
- 4h: commodity avg `0.0667` n `13`; crypto_alt avg `0.3272` n `240`; crypto_major avg `-0.1195` n `8`; equity avg `0.2023` n `170`; fx avg `-0.0033` n `6`; index avg `0.0597` n `27`; metal avg `0.1065` n `21`; unknown avg `261.614` n `1216`
- 24h: commodity avg `0.3162` n `13`; crypto_alt avg `6.1249` n `240`; crypto_major avg `6.2176` n `8`; equity avg `5.079` n `170`; fx avg `-0.1224` n `6`; index avg `0.501` n `27`; metal avg `0.7583` n `21`; unknown avg `287.4375` n `1116`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1865`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1778`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1624`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1564`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1436`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
