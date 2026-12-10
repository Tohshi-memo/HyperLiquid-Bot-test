# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T17:37:41.871843+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0459` n `13`; crypto_alt avg `-0.009` n `240`; crypto_major avg `-0.2309` n `8`; equity avg `-0.2162` n `169`; fx avg `-0.0047` n `6`; index avg `-0.0154` n `27`; metal avg `-0.0259` n `21`; unknown avg `1.4194` n `1272`
- 1h: commodity avg `0.1129` n `13`; crypto_alt avg `-0.1421` n `240`; crypto_major avg `-0.2925` n `8`; equity avg `-0.1561` n `169`; fx avg `0.0286` n `6`; index avg `-0.0239` n `27`; metal avg `-0.0173` n `21`; unknown avg `0.2326` n `1258`
- 4h: commodity avg `0.081` n `13`; crypto_alt avg `-1.0138` n `240`; crypto_major avg `-1.0742` n `8`; equity avg `-1.7402` n `169`; fx avg `-0.0245` n `6`; index avg `-0.2209` n `27`; metal avg `-0.5494` n `21`; unknown avg `386.8869` n `1244`
- 24h: commodity avg `0.1845` n `13`; crypto_alt avg `-0.4116` n `240`; crypto_major avg `-2.6805` n `8`; equity avg `-1.5613` n `169`; fx avg `-0.0774` n `6`; index avg `-0.2574` n `27`; metal avg `-0.6093` n `21`; unknown avg `76.7485` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1637`, n `669`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1368`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1236`, n `669`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0908`, n `669`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0839`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0727`, n `669`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0622`, n `669`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0621`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0608`, n `669`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0534`, n `669`, weak_sample_signal
