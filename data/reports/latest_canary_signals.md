# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T10:07:41.653157+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0208` n `13`; crypto_alt avg `-0.1762` n `240`; crypto_major avg `-0.0725` n `8`; equity avg `-0.1521` n `170`; fx avg `-0.0026` n `6`; index avg `-0.0113` n `27`; metal avg `0.0051` n `21`; unknown avg `-0.1703` n `1273`
- 1h: commodity avg `-0.0129` n `13`; crypto_alt avg `-0.2189` n `240`; crypto_major avg `-0.0468` n `8`; equity avg `-0.1698` n `170`; fx avg `-0.011` n `6`; index avg `-0.0135` n `27`; metal avg `0.0058` n `21`; unknown avg `2.1215` n `1273`
- 4h: commodity avg `-0.0004` n `13`; crypto_alt avg `-0.2104` n `240`; crypto_major avg `0.1957` n `8`; equity avg `-0.2621` n `170`; fx avg `-0.0053` n `6`; index avg `-0.012` n `27`; metal avg `0.0042` n `21`; unknown avg `1.1643` n `1224`
- 24h: commodity avg `0.0308` n `13`; crypto_alt avg `-1.2986` n `240`; crypto_major avg `-0.7454` n `8`; equity avg `-0.5371` n `170`; fx avg `-0.0166` n `6`; index avg `-0.0377` n `27`; metal avg `-0.041` n `21`; unknown avg `-0.274` n `976`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0604`, n `668`, weak_sample_signal
