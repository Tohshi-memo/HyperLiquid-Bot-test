# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T16:22:30.318262+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0056` n `13`; crypto_alt avg `-0.0453` n `240`; crypto_major avg `-0.0432` n `8`; equity avg `-0.0013` n `169`; fx avg `-0.0028` n `6`; index avg `0.0004` n `27`; metal avg `-0.0046` n `21`; unknown avg `7.4187` n `1261`
- 1h: commodity avg `-0.0171` n `13`; crypto_alt avg `-0.1887` n `240`; crypto_major avg `-0.2202` n `8`; equity avg `-0.1433` n `169`; fx avg `-0.0086` n `6`; index avg `-0.0191` n `27`; metal avg `-0.0097` n `21`; unknown avg `0.6866` n `1243`
- 4h: commodity avg `0.0163` n `13`; crypto_alt avg `-0.0088` n `240`; crypto_major avg `0.269` n `8`; equity avg `0.0062` n `169`; fx avg `-0.0163` n `6`; index avg `-0.0091` n `27`; metal avg `-0.0022` n `21`; unknown avg `0.4808` n `1238`
- 24h: commodity avg `0.0781` n `13`; crypto_alt avg `0.0255` n `240`; crypto_major avg `-0.0601` n `8`; equity avg `0.023` n `169`; fx avg `0.0052` n `6`; index avg `0.0008` n `27`; metal avg `-0.0003` n `21`; unknown avg `0.5697` n `1090`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1476`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1457`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1301`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
