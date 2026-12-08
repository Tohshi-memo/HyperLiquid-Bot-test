# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T08:37:29.867999+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0743` n `13`; crypto_alt avg `0.0994` n `240`; crypto_major avg `0.0088` n `8`; equity avg `0.0787` n `169`; fx avg `-0.0221` n `6`; index avg `0.0072` n `27`; metal avg `0.0161` n `21`; unknown avg `0.3503` n `1274`
- 1h: commodity avg `0.1448` n `13`; crypto_alt avg `0.1193` n `240`; crypto_major avg `-0.0597` n `8`; equity avg `-0.2827` n `169`; fx avg `0.0037` n `6`; index avg `-0.0164` n `27`; metal avg `-0.042` n `21`; unknown avg `1.3946` n `1202`
- 4h: commodity avg `0.2888` n `13`; crypto_alt avg `0.7582` n `240`; crypto_major avg `0.0773` n `8`; equity avg `0.2514` n `169`; fx avg `0.032` n `6`; index avg `0.0541` n `27`; metal avg `-0.0505` n `21`; unknown avg `1.011` n `1184`
- 24h: commodity avg `-0.8172` n `13`; crypto_alt avg `0.1562` n `240`; crypto_major avg `-3.3316` n `8`; equity avg `2.6682` n `169`; fx avg `0.1286` n `6`; index avg `0.0226` n `27`; metal avg `-0.2507` n `21`; unknown avg `11.5879` n `1126`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1188`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1075`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1059`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
