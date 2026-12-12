# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T13:22:26.520516+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0344` n `13`; crypto_alt avg `0.0083` n `240`; crypto_major avg `0.0194` n `8`; equity avg `0.0227` n `169`; fx avg `0.0025` n `6`; index avg `-0.0003` n `27`; metal avg `0.0039` n `21`; unknown avg `0.1634` n `1275`
- 1h: commodity avg `0.0419` n `13`; crypto_alt avg `-0.1456` n `240`; crypto_major avg `0.0513` n `8`; equity avg `0.081` n `169`; fx avg `0.0049` n `6`; index avg `-0.0035` n `27`; metal avg `-0.0041` n `21`; unknown avg `158.6216` n `1261`
- 4h: commodity avg `0.1464` n `13`; crypto_alt avg `-0.3559` n `240`; crypto_major avg `0.2816` n `8`; equity avg `0.1581` n `169`; fx avg `0.0017` n `6`; index avg `0.003` n `27`; metal avg `0.0114` n `21`; unknown avg `162.3233` n `1229`
- 24h: commodity avg `-0.6309` n `13`; crypto_alt avg `-0.5632` n `240`; crypto_major avg `1.3499` n `8`; equity avg `0.3415` n `169`; fx avg `-0.1023` n `6`; index avg `0.1046` n `27`; metal avg `-0.0436` n `21`; unknown avg `3.5163` n `1107`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1689`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1406`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
