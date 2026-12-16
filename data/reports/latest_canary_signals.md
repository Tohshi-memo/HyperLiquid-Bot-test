# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T19:37:31.330204+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0589` n `13`; crypto_alt avg `-0.3521` n `240`; crypto_major avg `-0.2471` n `8`; equity avg `-0.0833` n `170`; fx avg `0.0017` n `6`; index avg `-0.0018` n `27`; metal avg `-0.0092` n `21`; unknown avg `1.582` n `1278`
- 1h: commodity avg `-0.0736` n `13`; crypto_alt avg `0.6791` n `240`; crypto_major avg `0.8733` n `8`; equity avg `1.022` n `170`; fx avg `-0.0005` n `6`; index avg `0.1063` n `27`; metal avg `0.2363` n `21`; unknown avg `2.1248` n `1264`
- 4h: commodity avg `0.1213` n `13`; crypto_alt avg `0.5303` n `240`; crypto_major avg `1.0494` n `8`; equity avg `1.4259` n `170`; fx avg `-0.0412` n `6`; index avg `0.2041` n `27`; metal avg `0.1853` n `21`; unknown avg `6.002` n `1254`
- 24h: commodity avg `0.7887` n `13`; crypto_alt avg `-1.6318` n `240`; crypto_major avg `-3.4693` n `8`; equity avg `1.8928` n `170`; fx avg `-0.0535` n `6`; index avg `0.1782` n `27`; metal avg `-0.5404` n `21`; unknown avg `2.1827` n `1147`

## Correlations

- flow_alert_score -> metal_forward_1h_return_pct: corr `0.3098`, n `668`, moderate_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.288`, n `668`, moderate_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1917`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1796`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1669`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1562`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1486`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1443`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1273`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
