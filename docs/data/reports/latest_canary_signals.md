# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T08:07:35.269700+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.025` n `13`; crypto_alt avg `-0.0052` n `240`; crypto_major avg `0.0379` n `8`; equity avg `-0.02` n `170`; fx avg `0.0008` n `6`; index avg `0.0024` n `27`; metal avg `-0.0011` n `21`; unknown avg `-0.0009` n `1236`
- 1h: commodity avg `0.0303` n `13`; crypto_alt avg `0.2654` n `240`; crypto_major avg `0.3282` n `8`; equity avg `0.032` n `170`; fx avg `0.0068` n `6`; index avg `0.0048` n `27`; metal avg `0.0078` n `21`; unknown avg `0.1362` n `1234`
- 4h: commodity avg `0.0071` n `13`; crypto_alt avg `0.1526` n `240`; crypto_major avg `0.3932` n `8`; equity avg `0.1019` n `170`; fx avg `-0.004` n `6`; index avg `0.0155` n `27`; metal avg `0.0131` n `21`; unknown avg `-0.0353` n `1202`
- 24h: commodity avg `0.0337` n `13`; crypto_alt avg `-0.7753` n `240`; crypto_major avg `-0.9385` n `8`; equity avg `-0.3706` n `170`; fx avg `-0.0174` n `6`; index avg `-0.0277` n `27`; metal avg `-0.0388` n `21`; unknown avg `5.0907` n `920`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0629`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.057`, n `668`, weak_sample_signal
