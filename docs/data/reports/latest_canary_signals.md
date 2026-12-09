# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T16:37:32.426366+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.14` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.7035` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0175` n `13`; crypto_alt avg `-0.1594` n `240`; crypto_major avg `-0.3684` n `8`; equity avg `-0.1726` n `169`; fx avg `-0.0023` n `6`; index avg `-0.0166` n `27`; metal avg `-0.022` n `21`; unknown avg `-0.0819` n `1286`
- 1h: commodity avg `-0.0374` n `13`; crypto_alt avg `-0.4859` n `240`; crypto_major avg `-0.8908` n `8`; equity avg `-0.3015` n `169`; fx avg `-0.0195` n `6`; index avg `-0.0229` n `27`; metal avg `-0.0897` n `21`; unknown avg `0.3709` n `1250`
- 4h: commodity avg `0.098` n `13`; crypto_alt avg `1.3776` n `240`; crypto_major avg `1.851` n `8`; equity avg `2.3227` n `169`; fx avg `-0.0202` n `6`; index avg `0.1437` n `27`; metal avg `0.1475` n `21`; unknown avg `2.2451` n `1244`
- 24h: commodity avg `-0.1824` n `13`; crypto_alt avg `1.2846` n `240`; crypto_major avg `5.4117` n `8`; equity avg `3.0496` n `169`; fx avg `0.1036` n `6`; index avg `0.213` n `27`; metal avg `0.2709` n `21`; unknown avg `72.298` n `1080`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1498`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
