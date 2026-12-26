# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T19:52:27.196144+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0044` n `13`; crypto_alt avg `0.0876` n `240`; crypto_major avg `0.0948` n `8`; equity avg `0.066` n `206`; fx avg `0.0` n `6`; index avg `0.0016` n `27`; metal avg `0.0018` n `21`; unknown avg `0.2651` n `1367`
- 1h: commodity avg `-0.0047` n `13`; crypto_alt avg `0.0002` n `240`; crypto_major avg `-0.1203` n `8`; equity avg `0.0435` n `206`; fx avg `-0.0018` n `6`; index avg `0.0036` n `27`; metal avg `-0.0038` n `21`; unknown avg `3.9182` n `1353`
- 4h: commodity avg `0.0412` n `13`; crypto_alt avg `0.0337` n `240`; crypto_major avg `0.178` n `8`; equity avg `0.0436` n `203`; fx avg `0.0034` n `6`; index avg `0.0063` n `27`; metal avg `-0.011` n `21`; unknown avg `4.1253` n `1293`
- 24h: commodity avg `-0.0481` n `13`; crypto_alt avg `-0.1358` n `240`; crypto_major avg `-0.2051` n `8`; equity avg `0.0143` n `203`; fx avg `0.0528` n `6`; index avg `0.0017` n `27`; metal avg `-0.0203` n `21`; unknown avg `116.7705` n `991`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0724`, n `668`, weak_sample_signal
