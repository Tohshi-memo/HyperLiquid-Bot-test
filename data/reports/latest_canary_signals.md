# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T13:37:30.697772+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0483` n `13`; crypto_alt avg `0.1305` n `240`; crypto_major avg `0.0095` n `8`; equity avg `0.3171` n `168`; fx avg `0.0076` n `6`; index avg `0.0199` n `27`; metal avg `0.2638` n `21`; unknown avg `7.7817` n `1265`
- 1h: commodity avg `-0.2033` n `13`; crypto_alt avg `0.037` n `240`; crypto_major avg `-0.157` n `8`; equity avg `0.2592` n `168`; fx avg `-0.0277` n `6`; index avg `0.0223` n `27`; metal avg `0.397` n `21`; unknown avg `61.7239` n `1261`
- 4h: commodity avg `-0.1499` n `13`; crypto_alt avg `0.5553` n `240`; crypto_major avg `0.0545` n `8`; equity avg `0.865` n `168`; fx avg `-0.0117` n `6`; index avg `0.0907` n `27`; metal avg `0.524` n `21`; unknown avg `124.9535` n `1203`
- 24h: commodity avg `0.5339` n `13`; crypto_alt avg `-0.2808` n `240`; crypto_major avg `-1.0438` n `8`; equity avg `0.2612` n `168`; fx avg `0.0523` n `6`; index avg `0.0704` n `27`; metal avg `0.4149` n `21`; unknown avg `4.8804` n `1098`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0642`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.054`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0532`, n `668`, weak_sample_signal
