# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T01:37:28.932062+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0047` n `13`; crypto_alt avg `0.0649` n `240`; crypto_major avg `0.0353` n `8`; equity avg `-0.0451` n `169`; fx avg `0.0063` n `6`; index avg `0.0032` n `27`; metal avg `-0.0454` n `21`; unknown avg `-0.0618` n `1272`
- 1h: commodity avg `-0.0073` n `13`; crypto_alt avg `-0.1215` n `240`; crypto_major avg `-0.358` n `8`; equity avg `-0.413` n `169`; fx avg `0.025` n `6`; index avg `-0.07` n `27`; metal avg `0.0693` n `21`; unknown avg `-0.3848` n `1258`
- 4h: commodity avg `-0.0901` n `13`; crypto_alt avg `-0.523` n `240`; crypto_major avg `-0.7951` n `8`; equity avg `0.0012` n `169`; fx avg `0.009` n `6`; index avg `-0.0225` n `27`; metal avg `0.0395` n `21`; unknown avg `-0.1864` n `1234`
- 24h: commodity avg `-1.0557` n `13`; crypto_alt avg `0.3679` n `240`; crypto_major avg `-1.312` n `8`; equity avg `0.3328` n `169`; fx avg `0.0241` n `6`; index avg `-0.2036` n `27`; metal avg `-0.1875` n `21`; unknown avg `16.5453` n `1001`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1637`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1309`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1255`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1051`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
