# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T03:08:19.222982+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0645` n `13`; crypto_alt avg `0.1549` n `240`; crypto_major avg `0.1668` n `8`; equity avg `0.2589` n `170`; fx avg `-0.0086` n `6`; index avg `0.0185` n `27`; metal avg `-0.0106` n `21`; unknown avg `0.1844` n `1271`
- 1h: commodity avg `-0.0516` n `13`; crypto_alt avg `0.2318` n `240`; crypto_major avg `-0.0915` n `8`; equity avg `0.5265` n `170`; fx avg `-0.0329` n `6`; index avg `0.0685` n `27`; metal avg `-0.1068` n `21`; unknown avg `-0.1551` n `1269`
- 4h: commodity avg `0.1047` n `13`; crypto_alt avg `-0.2823` n `240`; crypto_major avg `-0.5671` n `8`; equity avg `0.4296` n `170`; fx avg `-0.0375` n `6`; index avg `0.021` n `27`; metal avg `-0.0992` n `21`; unknown avg `0.6598` n `1241`
- 24h: commodity avg `0.033` n `13`; crypto_alt avg `-1.6814` n `240`; crypto_major avg `-0.7998` n `8`; equity avg `0.3655` n `170`; fx avg `-0.0929` n `6`; index avg `0.0441` n `27`; metal avg `0.071` n `21`; unknown avg `1.2253` n `986`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0688`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
