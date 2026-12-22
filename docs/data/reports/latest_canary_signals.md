# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T03:07:39.989313+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0015` n `13`; crypto_alt avg `0.1029` n `240`; crypto_major avg `0.2082` n `8`; equity avg `-0.0449` n `188`; fx avg `-0.0111` n `6`; index avg `-0.0145` n `27`; metal avg `-0.0143` n `21`; unknown avg `-0.0224` n `1274`
- 1h: commodity avg `0.0628` n `13`; crypto_alt avg `0.5893` n `240`; crypto_major avg `0.8303` n `8`; equity avg `-0.237` n `188`; fx avg `-0.0214` n `6`; index avg `-0.0294` n `27`; metal avg `-0.1099` n `21`; unknown avg `1.7171` n `1278`
- 4h: commodity avg `-0.0169` n `13`; crypto_alt avg `0.3131` n `240`; crypto_major avg `0.7013` n `8`; equity avg `-0.4087` n `188`; fx avg `0.023` n `6`; index avg `-0.0841` n `27`; metal avg `-0.0775` n `21`; unknown avg `5.049` n `1256`
- 24h: commodity avg `0.2592` n `13`; crypto_alt avg `-1.9251` n `240`; crypto_major avg `-0.9458` n `8`; equity avg `-0.5551` n `187`; fx avg `-0.0215` n `6`; index avg `-0.0557` n `27`; metal avg `-0.3135` n `21`; unknown avg `0.2735` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0762`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.063`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.056`, n `668`, weak_sample_signal
