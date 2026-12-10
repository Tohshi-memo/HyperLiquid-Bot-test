# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T05:07:26.318025+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.007` n `13`; crypto_alt avg `0.0243` n `240`; crypto_major avg `-0.1052` n `8`; equity avg `-0.3487` n `169`; fx avg `0.0089` n `6`; index avg `-0.0448` n `27`; metal avg `0.0044` n `21`; unknown avg `3.2652` n `1256`
- 1h: commodity avg `0.0364` n `13`; crypto_alt avg `0.3926` n `240`; crypto_major avg `0.1114` n `8`; equity avg `-0.1729` n `169`; fx avg `-0.0013` n `6`; index avg `-0.0374` n `27`; metal avg `0.118` n `21`; unknown avg `2.6316` n `1252`
- 4h: commodity avg `-0.1013` n `13`; crypto_alt avg `0.632` n `240`; crypto_major avg `-0.3744` n `8`; equity avg `-0.9469` n `169`; fx avg `0.0268` n `6`; index avg `-0.0536` n `27`; metal avg `-0.0517` n `21`; unknown avg `2.7914` n `1242`
- 24h: commodity avg `-0.3295` n `13`; crypto_alt avg `1.9047` n `240`; crypto_major avg `2.7492` n `8`; equity avg `2.3515` n `169`; fx avg `0.0801` n `6`; index avg `0.1174` n `27`; metal avg `0.1927` n `21`; unknown avg `152.8932` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1265`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.065`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0601`, n `668`, weak_sample_signal
