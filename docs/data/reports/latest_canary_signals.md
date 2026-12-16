# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T19:22:38.243000+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0075` n `13`; crypto_alt avg `-0.1166` n `240`; crypto_major avg `-0.1106` n `8`; equity avg `0.0829` n `170`; fx avg `-0.0002` n `6`; index avg `0.0127` n `27`; metal avg `0.0245` n `21`; unknown avg `0.0614` n `1278`
- 1h: commodity avg `0.0337` n `13`; crypto_alt avg `1.017` n `240`; crypto_major avg `1.4496` n `8`; equity avg `1.4384` n `170`; fx avg `-0.0037` n `6`; index avg `0.1476` n `27`; metal avg `0.271` n `21`; unknown avg `2.0223` n `1264`
- 4h: commodity avg `0.2394` n `13`; crypto_alt avg `0.5434` n `240`; crypto_major avg `0.8201` n `8`; equity avg `0.8355` n `170`; fx avg `-0.0491` n `6`; index avg `0.1398` n `27`; metal avg `0.1243` n `21`; unknown avg `0.8808` n `1252`
- 24h: commodity avg `0.7713` n `13`; crypto_alt avg `-1.3669` n `240`; crypto_major avg `-3.3109` n `8`; equity avg `1.8333` n `170`; fx avg `-0.0532` n `6`; index avg `0.1702` n `27`; metal avg `-0.5374` n `21`; unknown avg `1.2405` n `1147`

## Correlations

- flow_alert_score -> metal_forward_1h_return_pct: corr `0.3134`, n `668`, moderate_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.2946`, n `668`, moderate_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1652`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.155`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1452`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1361`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.129`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
