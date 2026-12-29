# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T13:52:29.266029+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0713` n `13`; crypto_alt avg `-0.1985` n `240`; crypto_major avg `-0.0977` n `8`; equity avg `-0.1119` n `206`; fx avg `0.0191` n `6`; index avg `-0.0114` n `27`; metal avg `-0.0029` n `21`; unknown avg `0.2253` n `1410`
- 1h: commodity avg `0.0099` n `13`; crypto_alt avg `-0.1208` n `240`; crypto_major avg `-0.1401` n `8`; equity avg `-0.0063` n `206`; fx avg `0.019` n `6`; index avg `-0.0143` n `27`; metal avg `-0.0624` n `21`; unknown avg `0.036` n `1382`
- 4h: commodity avg `-0.2287` n `13`; crypto_alt avg `-0.3225` n `240`; crypto_major avg `-0.8758` n `8`; equity avg `-0.1114` n `206`; fx avg `0.0278` n `6`; index avg `-0.014` n `27`; metal avg `-0.2709` n `21`; unknown avg `1.7777` n `1365`
- 24h: commodity avg `-0.5688` n `13`; crypto_alt avg `1.0918` n `240`; crypto_major avg `-0.7019` n `8`; equity avg `1.1984` n `206`; fx avg `-0.0812` n `6`; index avg `0.1132` n `27`; metal avg `0.3308` n `21`; unknown avg `2.7504` n `1104`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1347`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1294`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
