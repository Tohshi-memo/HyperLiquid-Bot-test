# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T01:52:31.191846+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0192` n `13`; crypto_alt avg `0.3977` n `240`; crypto_major avg `0.3995` n `8`; equity avg `0.0461` n `188`; fx avg `0.0133` n `6`; index avg `0.0024` n `27`; metal avg `0.034` n `21`; unknown avg `1.4373` n `1292`
- 1h: commodity avg `-0.1071` n `13`; crypto_alt avg `-0.0181` n `240`; crypto_major avg `-0.1956` n `8`; equity avg `0.2055` n `188`; fx avg `-0.004` n `6`; index avg `0.0175` n `27`; metal avg `0.0038` n `21`; unknown avg `1.7115` n `1274`
- 4h: commodity avg `-0.0898` n `13`; crypto_alt avg `-0.1533` n `240`; crypto_major avg `0.0811` n `8`; equity avg `0.0996` n `188`; fx avg `0.0095` n `6`; index avg `-0.0201` n `27`; metal avg `0.0093` n `21`; unknown avg `2.2389` n `1236`
- 24h: commodity avg `0.2088` n `13`; crypto_alt avg `-2.202` n `240`; crypto_major avg `-1.8618` n `8`; equity avg `0.413` n `187`; fx avg `-0.058` n `6`; index avg `0.0608` n `27`; metal avg `-0.4547` n `21`; unknown avg `0.5143` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1245`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
