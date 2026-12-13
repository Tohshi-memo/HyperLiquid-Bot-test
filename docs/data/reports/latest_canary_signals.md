# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T04:52:24.772475+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0097` n `13`; crypto_alt avg `0.1472` n `240`; crypto_major avg `0.2024` n `8`; equity avg `0.0421` n `169`; fx avg `0.0005` n `6`; index avg `0.0029` n `27`; metal avg `0.0043` n `21`; unknown avg `0.136` n `1278`
- 1h: commodity avg `0.0178` n `13`; crypto_alt avg `0.1704` n `240`; crypto_major avg `0.3895` n `8`; equity avg `0.0179` n `169`; fx avg `0.0032` n `6`; index avg `0.0074` n `27`; metal avg `0.0022` n `21`; unknown avg `0.1643` n `1246`
- 4h: commodity avg `0.0309` n `13`; crypto_alt avg `-0.0274` n `240`; crypto_major avg `0.884` n `8`; equity avg `0.1704` n `169`; fx avg `-0.0047` n `6`; index avg `0.0211` n `27`; metal avg `0.025` n `21`; unknown avg `0.0147` n `1244`
- 24h: commodity avg `0.094` n `13`; crypto_alt avg `-0.1795` n `240`; crypto_major avg `0.7353` n `8`; equity avg `0.2687` n `169`; fx avg `0.0023` n `6`; index avg `0.0096` n `27`; metal avg `0.0247` n `21`; unknown avg `110.5494` n `1093`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1558`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
