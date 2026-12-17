# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T12:22:30.852679+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1035` n `13`; crypto_alt avg `0.0584` n `240`; crypto_major avg `0.1247` n `8`; equity avg `0.2645` n `170`; fx avg `-0.0093` n `6`; index avg `0.0178` n `27`; metal avg `0.0816` n `21`; unknown avg `-0.0595` n `1280`
- 1h: commodity avg `-0.1371` n `13`; crypto_alt avg `0.3361` n `240`; crypto_major avg `0.1198` n `8`; equity avg `0.3276` n `170`; fx avg `-0.0471` n `6`; index avg `0.0201` n `27`; metal avg `0.126` n `21`; unknown avg `-0.0424` n `1248`
- 4h: commodity avg `0.0305` n `13`; crypto_alt avg `0.892` n `240`; crypto_major avg `1.0644` n `8`; equity avg `1.2242` n `170`; fx avg `-0.033` n `6`; index avg `0.1078` n `27`; metal avg `0.1783` n `21`; unknown avg `-0.0077` n `1250`
- 24h: commodity avg `0.8455` n `13`; crypto_alt avg `3.5142` n `240`; crypto_major avg `3.5075` n `8`; equity avg `4.6725` n `170`; fx avg `-0.0912` n `6`; index avg `0.4135` n `27`; metal avg `0.6447` n `21`; unknown avg `2.8603` n `1100`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1716`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1371`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
