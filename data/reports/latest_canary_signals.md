# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T13:37:38.226999+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1097` n `13`; crypto_alt avg `-0.0471` n `240`; crypto_major avg `-0.1613` n `8`; equity avg `-0.3753` n `170`; fx avg `0.0097` n `6`; index avg `-0.0497` n `27`; metal avg `-0.0636` n `21`; unknown avg `0.215` n `1280`
- 1h: commodity avg `0.0386` n `13`; crypto_alt avg `0.1191` n `240`; crypto_major avg `-0.2811` n `8`; equity avg `-0.5199` n `170`; fx avg `-0.0153` n `6`; index avg `-0.0658` n `27`; metal avg `0.0637` n `21`; unknown avg `0.3573` n `1260`
- 4h: commodity avg `-0.0394` n `13`; crypto_alt avg `0.622` n `240`; crypto_major avg `0.9109` n `8`; equity avg `-0.2095` n `170`; fx avg `-0.0729` n `6`; index avg `-0.057` n `27`; metal avg `0.1263` n `21`; unknown avg `0.4414` n `1248`
- 24h: commodity avg `0.4285` n `13`; crypto_alt avg `3.2745` n `240`; crypto_major avg `3.5817` n `8`; equity avg `3.5882` n `170`; fx avg `-0.1471` n `6`; index avg `0.3077` n `27`; metal avg `0.9004` n `21`; unknown avg `2.2922` n `1100`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1616`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1535`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1324`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0608`, n `668`, weak_sample_signal
