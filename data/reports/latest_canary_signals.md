# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T12:07:35.947234+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0088` n `13`; crypto_alt avg `-0.0322` n `240`; crypto_major avg `0.0816` n `8`; equity avg `-0.0409` n `170`; fx avg `-0.0004` n `6`; index avg `-0.0029` n `27`; metal avg `-0.0012` n `21`; unknown avg `0.1015` n `1261`
- 1h: commodity avg `0.0222` n `13`; crypto_alt avg `-0.0104` n `240`; crypto_major avg `0.3596` n `8`; equity avg `0.0126` n `170`; fx avg `0.0031` n `6`; index avg `0.0001` n `27`; metal avg `0.0012` n `21`; unknown avg `0.2307` n `1261`
- 4h: commodity avg `0.003` n `13`; crypto_alt avg `-0.6385` n `240`; crypto_major avg `0.1747` n `8`; equity avg `-0.2793` n `170`; fx avg `0.0019` n `6`; index avg `-0.0174` n `27`; metal avg `0.0037` n `21`; unknown avg `0.5507` n `1252`
- 24h: commodity avg `0.0543` n `13`; crypto_alt avg `-1.2544` n `240`; crypto_major avg `-0.6126` n `8`; equity avg `-0.5321` n `170`; fx avg `-0.001` n `6`; index avg `-0.0284` n `27`; metal avg `-0.044` n `21`; unknown avg `-0.4319` n `986`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0649`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0565`, n `668`, weak_sample_signal
