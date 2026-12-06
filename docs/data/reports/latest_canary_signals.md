# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T08:37:36.899863+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0022` n `13`; crypto_alt avg `0.082` n `240`; crypto_major avg `-0.0136` n `8`; equity avg `0.019` n `169`; fx avg `-0.0045` n `6`; index avg `0.0003` n `27`; metal avg `0.0087` n `21`; unknown avg `0.1054` n `1271`
- 1h: commodity avg `0.02` n `13`; crypto_alt avg `0.1806` n `240`; crypto_major avg `-0.1536` n `8`; equity avg `-0.0206` n `169`; fx avg `-0.0084` n `6`; index avg `-0.0041` n `27`; metal avg `0.0091` n `21`; unknown avg `133.3364` n `1211`
- 4h: commodity avg `0.0013` n `13`; crypto_alt avg `0.5399` n `240`; crypto_major avg `-0.1453` n `8`; equity avg `0.0098` n `169`; fx avg `0.0007` n `6`; index avg `-0.0135` n `27`; metal avg `0.0203` n `21`; unknown avg `0.0628` n `1187`
- 24h: commodity avg `0.0566` n `13`; crypto_alt avg `-0.136` n `240`; crypto_major avg `-0.6396` n `8`; equity avg `-0.2047` n `169`; fx avg `0.0612` n `6`; index avg `-0.1019` n `27`; metal avg `0.0019` n `21`; unknown avg `252.4895` n `1037`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1362`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
