# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T09:37:39.817381+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0083` n `13`; crypto_alt avg `0.0942` n `240`; crypto_major avg `0.2284` n `8`; equity avg `0.309` n `170`; fx avg `-0.0082` n `6`; index avg `0.0393` n `27`; metal avg `0.0448` n `21`; unknown avg `0.7135` n `1280`
- 1h: commodity avg `-0.0186` n `13`; crypto_alt avg `0.1114` n `240`; crypto_major avg `-0.2068` n `8`; equity avg `0.8156` n `170`; fx avg `-0.0013` n `6`; index avg `0.0771` n `27`; metal avg `0.13` n `21`; unknown avg `0.642` n `1260`
- 4h: commodity avg `-0.0876` n `13`; crypto_alt avg `0.2876` n `240`; crypto_major avg `0.3727` n `8`; equity avg `1.1992` n `170`; fx avg `0.0226` n `6`; index avg `0.1375` n `27`; metal avg `0.1657` n `21`; unknown avg `0.9216` n `1152`
- 24h: commodity avg `1.0757` n `13`; crypto_alt avg `2.8863` n `240`; crypto_major avg `2.3102` n `8`; equity avg `4.3466` n `170`; fx avg `-0.1642` n `6`; index avg `0.3836` n `27`; metal avg `0.6702` n `21`; unknown avg `2.5239` n `1099`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0993`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.063`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.061`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0454`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0438`, n `668`, weak_sample_signal
