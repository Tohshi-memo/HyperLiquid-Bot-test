# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T10:37:31.827205+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0084` n `13`; crypto_alt avg `0.4122` n `240`; crypto_major avg `0.5404` n `8`; equity avg `0.1493` n `170`; fx avg `0.0143` n `6`; index avg `0.0146` n `27`; metal avg `-0.0294` n `21`; unknown avg `0.1696` n `1278`
- 1h: commodity avg `-0.0004` n `13`; crypto_alt avg `0.4375` n `240`; crypto_major avg `0.8487` n `8`; equity avg `-0.0418` n `170`; fx avg `0.0029` n `6`; index avg `0.0002` n `27`; metal avg `-0.0544` n `21`; unknown avg `0.4685` n `1260`
- 4h: commodity avg `0.0681` n `13`; crypto_alt avg `0.756` n `240`; crypto_major avg `1.0106` n `8`; equity avg `0.8974` n `170`; fx avg `0.0572` n `6`; index avg `0.1052` n `27`; metal avg `-0.0091` n `21`; unknown avg `0.76` n `1172`
- 24h: commodity avg `0.9569` n `13`; crypto_alt avg `3.0397` n `240`; crypto_major avg `3.2909` n `8`; equity avg `4.7233` n `170`; fx avg `-0.1543` n `6`; index avg `0.4433` n `27`; metal avg `0.6721` n `21`; unknown avg `2.8686` n `1101`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1787`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0756`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0642`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0517`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0476`, n `668`, weak_sample_signal
