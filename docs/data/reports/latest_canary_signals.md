# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T05:22:26.425425+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0082` n `13`; crypto_alt avg `0.2181` n `240`; crypto_major avg `0.1777` n `8`; equity avg `0.0195` n `169`; fx avg `-0.0106` n `6`; index avg `0.0067` n `27`; metal avg `-0.0452` n `21`; unknown avg `0.21` n `1268`
- 1h: commodity avg `0.0096` n `13`; crypto_alt avg `0.4028` n `240`; crypto_major avg `0.4808` n `8`; equity avg `0.3429` n `169`; fx avg `0.002` n `6`; index avg `0.064` n `27`; metal avg `-0.0216` n `21`; unknown avg `39.8787` n `1254`
- 4h: commodity avg `0.0302` n `13`; crypto_alt avg `1.1718` n `240`; crypto_major avg `1.0895` n `8`; equity avg `1.6876` n `169`; fx avg `0.053` n `6`; index avg `0.2155` n `27`; metal avg `-0.0505` n `21`; unknown avg `0.5686` n `1238`
- 24h: commodity avg `-1.1788` n `13`; crypto_alt avg `0.181` n `240`; crypto_major avg `-2.1596` n `8`; equity avg `2.8774` n `169`; fx avg `0.1033` n `6`; index avg `0.0471` n `27`; metal avg `-0.1144` n `21`; unknown avg `178.7174` n `1002`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1398`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1275`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
