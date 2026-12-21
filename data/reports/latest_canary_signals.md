# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T06:37:46.410069+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0014` n `13`; crypto_alt avg `0.0953` n `240`; crypto_major avg `0.2634` n `8`; equity avg `0.0379` n `170`; fx avg `-0.0027` n `6`; index avg `-0.0018` n `27`; metal avg `-0.0346` n `21`; unknown avg `-0.2018` n `1289`
- 1h: commodity avg `-0.1008` n `13`; crypto_alt avg `0.3862` n `240`; crypto_major avg `0.7036` n `8`; equity avg `0.1829` n `170`; fx avg `0.0047` n `6`; index avg `0.0127` n `27`; metal avg `0.0093` n `21`; unknown avg `0.9804` n `1243`
- 4h: commodity avg `-0.169` n `13`; crypto_alt avg `0.2046` n `240`; crypto_major avg `0.3182` n `8`; equity avg `1.0458` n `170`; fx avg `-0.0558` n `6`; index avg `0.092` n `27`; metal avg `-0.0009` n `21`; unknown avg `0.0505` n `1221`
- 24h: commodity avg `-0.0494` n `13`; crypto_alt avg `-1.9726` n `240`; crypto_major avg `-0.8794` n `8`; equity avg `0.9655` n `170`; fx avg `-0.1115` n `6`; index avg `0.0875` n `27`; metal avg `0.077` n `21`; unknown avg `1.0032` n `978`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0695`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0571`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0558`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0545`, n `668`, weak_sample_signal
