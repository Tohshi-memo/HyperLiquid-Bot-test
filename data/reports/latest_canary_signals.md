# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T04:52:36.375525+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0327` n `13`; crypto_alt avg `0.029` n `240`; crypto_major avg `-0.1173` n `8`; equity avg `0.1647` n `188`; fx avg `-0.0032` n `6`; index avg `0.0178` n `27`; metal avg `-0.0326` n `21`; unknown avg `3.5449` n `1368`
- 1h: commodity avg `0.0252` n `13`; crypto_alt avg `0.3022` n `240`; crypto_major avg `0.3279` n `8`; equity avg `0.3225` n `188`; fx avg `-0.0242` n `6`; index avg `0.0249` n `27`; metal avg `-0.1206` n `21`; unknown avg `1.4194` n `1336`
- 4h: commodity avg `-0.097` n `13`; crypto_alt avg `-0.5986` n `240`; crypto_major avg `-0.8127` n `8`; equity avg `-0.7085` n `188`; fx avg `-0.0433` n `6`; index avg `-0.0982` n `27`; metal avg `-0.29` n `21`; unknown avg `3.4024` n `1338`
- 24h: commodity avg `0.594` n `13`; crypto_alt avg `0.8398` n `240`; crypto_major avg `1.8553` n `8`; equity avg `-1.6453` n `188`; fx avg `-0.0129` n `6`; index avg `-0.0804` n `27`; metal avg `-0.1985` n `21`; unknown avg `3.0421` n `1018`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0643`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0624`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0623`, n `668`, weak_sample_signal
