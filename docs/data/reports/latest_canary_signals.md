# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T23:51:48.638750+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0007` n `13`; crypto_alt avg `0.1961` n `240`; crypto_major avg `0.18` n `8`; equity avg `0.1687` n `170`; fx avg `0.007` n `6`; index avg `0.0099` n `27`; metal avg `0.0425` n `21`; unknown avg `1.2057` n `1287`
- 1h: commodity avg `-0.0455` n `13`; crypto_alt avg `0.8582` n `240`; crypto_major avg `0.9805` n `8`; equity avg `0.6029` n `170`; fx avg `0.0008` n `6`; index avg `0.0665` n `27`; metal avg `0.2432` n `21`; unknown avg `1.2219` n `1245`
- 4h: commodity avg `-0.089` n `13`; crypto_alt avg `-1.0184` n `240`; crypto_major avg `-0.8875` n `8`; equity avg `0.1472` n `170`; fx avg `-0.0395` n `6`; index avg `0.0285` n `27`; metal avg `0.2232` n `21`; unknown avg `221.8402` n `1089`
- 24h: commodity avg `-0.0879` n `13`; crypto_alt avg `-2.2697` n `240`; crypto_major avg `-1.2026` n `8`; equity avg `-0.1033` n `170`; fx avg `-0.0367` n `6`; index avg `0.0171` n `27`; metal avg `0.2219` n `21`; unknown avg `0.4441` n `1004`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0652`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0558`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0556`, n `668`, weak_sample_signal
