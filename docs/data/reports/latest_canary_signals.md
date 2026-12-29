# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T17:37:35.195974+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.042` n `13`; crypto_alt avg `-0.2336` n `240`; crypto_major avg `-0.3333` n `8`; equity avg `-0.1655` n `206`; fx avg `0.0094` n `6`; index avg `-0.0145` n `27`; metal avg `-0.0558` n `21`; unknown avg `0.3635` n `1408`
- 1h: commodity avg `0.0177` n `13`; crypto_alt avg `0.1763` n `240`; crypto_major avg `0.0496` n `8`; equity avg `-0.2304` n `206`; fx avg `-0.0088` n `6`; index avg `-0.0233` n `27`; metal avg `-0.0583` n `21`; unknown avg `0.4489` n `1380`
- 4h: commodity avg `-0.0116` n `13`; crypto_alt avg `-0.3045` n `240`; crypto_major avg `-0.1024` n `8`; equity avg `-0.7679` n `206`; fx avg `-0.0867` n `6`; index avg `-0.069` n `27`; metal avg `-0.4015` n `21`; unknown avg `1.0356` n `1364`
- 24h: commodity avg `-0.0019` n `13`; crypto_alt avg `1.5374` n `240`; crypto_major avg `-0.4653` n `8`; equity avg `0.0338` n `206`; fx avg `-0.1495` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0506` n `21`; unknown avg `1.1114` n `1128`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1375`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1298`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1291`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
