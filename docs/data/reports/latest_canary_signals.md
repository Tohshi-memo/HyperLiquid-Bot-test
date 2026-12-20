# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T22:07:26.852831+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0154` n `13`; crypto_alt avg `-0.0241` n `240`; crypto_major avg `0.0837` n `8`; equity avg `-0.0012` n `170`; fx avg `-0.0321` n `6`; index avg `0.0065` n `27`; metal avg `0.003` n `21`; unknown avg `0.1855` n `1261`
- 1h: commodity avg `-0.0002` n `13`; crypto_alt avg `-0.5147` n `240`; crypto_major avg `-0.5471` n `8`; equity avg `-0.1249` n `170`; fx avg `-0.0378` n `6`; index avg `-0.013` n `27`; metal avg `-0.008` n `21`; unknown avg `160.7571` n `1261`
- 4h: commodity avg `-0.0437` n `13`; crypto_alt avg `-0.671` n `240`; crypto_major avg `-0.4368` n `8`; equity avg `-0.0634` n `170`; fx avg `-0.04` n `6`; index avg `-0.007` n `27`; metal avg `-0.0026` n `21`; unknown avg `217.9681` n `1105`
- 24h: commodity avg `-0.0093` n `13`; crypto_alt avg `-2.1397` n `240`; crypto_major avg `-0.9536` n `8`; equity avg `-0.4331` n `170`; fx avg `-0.0501` n `6`; index avg `-0.0236` n `27`; metal avg `-0.0089` n `21`; unknown avg `-0.0666` n `1028`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0627`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0561`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0525`, n `668`, weak_sample_signal
