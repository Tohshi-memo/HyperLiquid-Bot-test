# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T20:37:25.552768+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0074` n `13`; crypto_alt avg `0.0739` n `240`; crypto_major avg `-0.0202` n `8`; equity avg `-0.0048` n `169`; fx avg `0.0005` n `6`; index avg `0.0019` n `27`; metal avg `-0.0078` n `21`; unknown avg `0.8906` n `1275`
- 1h: commodity avg `0.05` n `13`; crypto_alt avg `0.188` n `240`; crypto_major avg `0.1151` n `8`; equity avg `0.0047` n `169`; fx avg `0.004` n `6`; index avg `0.0043` n `27`; metal avg `-0.0196` n `21`; unknown avg `-0.1268` n `1249`
- 4h: commodity avg `0.0315` n `13`; crypto_alt avg `0.4533` n `240`; crypto_major avg `0.6334` n `8`; equity avg `0.1445` n `169`; fx avg `0.0257` n `6`; index avg `-0.025` n `27`; metal avg `0.0078` n `21`; unknown avg `1.8539` n `1203`
- 24h: commodity avg `0.0688` n `13`; crypto_alt avg `0.3775` n `240`; crypto_major avg `1.0246` n `8`; equity avg `0.1825` n `169`; fx avg `0.0139` n `6`; index avg `0.0319` n `27`; metal avg `0.0249` n `21`; unknown avg `-0.5806` n `1042`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1449`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1447`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
