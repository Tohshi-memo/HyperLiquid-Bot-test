# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T09:37:30.022699+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0668` n `13`; crypto_alt avg `-0.1965` n `240`; crypto_major avg `-0.137` n `8`; equity avg `-0.1206` n `169`; fx avg `-0.0047` n `6`; index avg `-0.0058` n `27`; metal avg `-0.0322` n `21`; unknown avg `4.5089` n `1272`
- 1h: commodity avg `-0.1861` n `13`; crypto_alt avg `-0.0035` n `240`; crypto_major avg `-0.0625` n `8`; equity avg `0.252` n `169`; fx avg `0.0097` n `6`; index avg `0.0464` n `27`; metal avg `0.0477` n `21`; unknown avg `1.7936` n `1250`
- 4h: commodity avg `-0.2264` n `13`; crypto_alt avg `0.6066` n `240`; crypto_major avg `1.0581` n `8`; equity avg `0.6066` n `169`; fx avg `0.0279` n `6`; index avg `0.1022` n `27`; metal avg `0.1924` n `21`; unknown avg `190.2291` n `1060`
- 24h: commodity avg `-0.0076` n `13`; crypto_alt avg `4.6627` n `240`; crypto_major avg `6.0145` n `8`; equity avg `0.3849` n `169`; fx avg `-0.0843` n `6`; index avg `0.1168` n `27`; metal avg `0.1489` n `21`; unknown avg `2.1316` n `959`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1575`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1283`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1246`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
