# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T03:22:28.021494+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0094` n `13`; crypto_alt avg `-0.1966` n `240`; crypto_major avg `-0.1462` n `8`; equity avg `-0.011` n `169`; fx avg `-0.0063` n `6`; index avg `-0.0174` n `27`; metal avg `-0.0058` n `21`; unknown avg `-0.0459` n `1276`
- 1h: commodity avg `0.0115` n `13`; crypto_alt avg `-0.0124` n `240`; crypto_major avg `0.2527` n `8`; equity avg `0.0628` n `169`; fx avg `-0.0054` n `6`; index avg `-0.0136` n `27`; metal avg `0.0134` n `21`; unknown avg `1.6886` n `1266`
- 4h: commodity avg `0.0032` n `13`; crypto_alt avg `0.9673` n `240`; crypto_major avg `1.0601` n `8`; equity avg `0.2705` n `169`; fx avg `0.0005` n `6`; index avg `0.0059` n `27`; metal avg `0.0119` n `21`; unknown avg `2.0828` n `1250`
- 24h: commodity avg `0.0582` n `13`; crypto_alt avg `0.1696` n `240`; crypto_major avg `0.8859` n `8`; equity avg `0.2933` n `169`; fx avg `0.0123` n `6`; index avg `-0.016` n `27`; metal avg `0.0206` n `21`; unknown avg `110.4811` n `1099`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1568`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1281`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
