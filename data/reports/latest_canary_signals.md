# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T05:37:29.031458+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.059` n `13`; crypto_alt avg `0.0913` n `240`; crypto_major avg `0.0475` n `8`; equity avg `0.0779` n `169`; fx avg `-0.0016` n `6`; index avg `-0.0009` n `27`; metal avg `0.0382` n `21`; unknown avg `187.2526` n `1270`
- 1h: commodity avg `-0.1495` n `13`; crypto_alt avg `-0.5004` n `240`; crypto_major avg `-0.5849` n `8`; equity avg `-0.2049` n `169`; fx avg `-0.0058` n `6`; index avg `-0.0431` n `27`; metal avg `0.0632` n `21`; unknown avg `13.7408` n `1254`
- 4h: commodity avg `-0.4381` n `13`; crypto_alt avg `-0.564` n `240`; crypto_major avg `-0.6376` n `8`; equity avg `0.0344` n `169`; fx avg `-0.038` n `6`; index avg `-0.0603` n `27`; metal avg `-0.0946` n `21`; unknown avg `4.0709` n `1232`
- 24h: commodity avg `-0.307` n `13`; crypto_alt avg `-2.7263` n `240`; crypto_major avg `-3.1409` n `8`; equity avg `-3.9775` n `169`; fx avg `-0.1532` n `6`; index avg `-0.5595` n `27`; metal avg `-1.2424` n `21`; unknown avg `586.9787` n `994`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1612`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1407`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1379`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1199`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
