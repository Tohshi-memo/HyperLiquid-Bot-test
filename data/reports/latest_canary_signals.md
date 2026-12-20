# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T04:52:29.007580+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0021` n `13`; crypto_alt avg `-0.0621` n `240`; crypto_major avg `0.0049` n `8`; equity avg `-0.0061` n `170`; fx avg `-0.0016` n `6`; index avg `0.0039` n `27`; metal avg `0.0007` n `21`; unknown avg `0.3624` n `1286`
- 1h: commodity avg `0.0078` n `13`; crypto_alt avg `-0.1305` n `240`; crypto_major avg `0.106` n `8`; equity avg `0.0348` n `170`; fx avg `-0.0179` n `6`; index avg `0.0044` n `27`; metal avg `-0.0006` n `21`; unknown avg `0.3747` n `1256`
- 4h: commodity avg `-0.0157` n `13`; crypto_alt avg `-0.9603` n `240`; crypto_major avg `-0.9829` n `8`; equity avg `-0.2233` n `170`; fx avg `-0.0311` n `6`; index avg `-0.0121` n `27`; metal avg `-0.0347` n `21`; unknown avg `1.5937` n `1254`
- 24h: commodity avg `0.041` n `13`; crypto_alt avg `-0.6613` n `240`; crypto_major avg `-0.4331` n `8`; equity avg `-0.3029` n `170`; fx avg `-0.0307` n `6`; index avg `-0.0268` n `27`; metal avg `-0.0417` n `21`; unknown avg `5.374` n `928`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1199`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0566`, n `668`, weak_sample_signal
