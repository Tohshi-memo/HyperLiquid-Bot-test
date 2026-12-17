# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T15:52:31.448469+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0436` n `13`; crypto_alt avg `0.0354` n `240`; crypto_major avg `0.2566` n `8`; equity avg `0.4133` n `170`; fx avg `0.0247` n `6`; index avg `0.0382` n `27`; metal avg `0.0634` n `21`; unknown avg `1.5004` n `1280`
- 1h: commodity avg `-0.0219` n `13`; crypto_alt avg `0.2715` n `240`; crypto_major avg `0.3869` n `8`; equity avg `0.4811` n `170`; fx avg `0.035` n `6`; index avg `0.0694` n `27`; metal avg `-0.0126` n `21`; unknown avg `0.2636` n `1258`
- 4h: commodity avg `-0.3142` n `13`; crypto_alt avg `0.5586` n `240`; crypto_major avg `0.3304` n `8`; equity avg `1.4958` n `170`; fx avg `-0.1247` n `6`; index avg `0.16` n `27`; metal avg `0.0827` n `21`; unknown avg `0.3554` n `1246`
- 24h: commodity avg `0.3384` n `13`; crypto_alt avg `5.0521` n `240`; crypto_major avg `6.1595` n `8`; equity avg `6.2842` n `170`; fx avg `-0.1827` n `6`; index avg `0.5954` n `27`; metal avg `0.8884` n `21`; unknown avg `6.4889` n `1100`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.163`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1531`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1433`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.14`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.128`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0593`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0569`, n `668`, weak_sample_signal
