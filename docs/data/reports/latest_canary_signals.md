# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T22:22:30.374525+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0016` n `13`; crypto_alt avg `0.0651` n `240`; crypto_major avg `-0.0317` n `8`; equity avg `-0.0558` n `188`; fx avg `-0.004` n `6`; index avg `-0.0099` n `27`; metal avg `0.0062` n `21`; unknown avg `1.8332` n `1296`
- 1h: commodity avg `0.0123` n `13`; crypto_alt avg `-0.1543` n `240`; crypto_major avg `0.3294` n `8`; equity avg `-0.1833` n `188`; fx avg `-0.0039` n `6`; index avg `-0.0141` n `27`; metal avg `0.0087` n `21`; unknown avg `246.8744` n `1266`
- 4h: commodity avg `0.1396` n `13`; crypto_alt avg `0.2029` n `240`; crypto_major avg `0.2002` n `8`; equity avg `-0.0439` n `188`; fx avg `-0.0023` n `6`; index avg `0.0395` n `27`; metal avg `0.0371` n `21`; unknown avg `0.5353` n `1092`
- 24h: commodity avg `0.3081` n `13`; crypto_alt avg `-2.8105` n `240`; crypto_major avg `-2.5506` n `8`; equity avg `0.1524` n `187`; fx avg `-0.086` n `6`; index avg `0.0364` n `27`; metal avg `-0.1962` n `21`; unknown avg `-0.3369` n `838`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1242`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
