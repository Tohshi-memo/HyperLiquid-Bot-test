# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T14:07:40.796360+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0314` n `13`; crypto_alt avg `-0.165` n `240`; crypto_major avg `-0.3729` n `8`; equity avg `-0.1292` n `168`; fx avg `-0.0235` n `6`; index avg `-0.011` n `27`; metal avg `-0.0764` n `21`; unknown avg `0.0997` n `1253`
- 1h: commodity avg `-0.1167` n `13`; crypto_alt avg `0.2357` n `240`; crypto_major avg `-0.1419` n `8`; equity avg `0.2784` n `168`; fx avg `-0.0186` n `6`; index avg `0.0258` n `27`; metal avg `0.4065` n `21`; unknown avg `0.6077` n `1257`
- 4h: commodity avg `-0.2407` n `13`; crypto_alt avg `0.9882` n `240`; crypto_major avg `-0.0305` n `8`; equity avg `0.8151` n `168`; fx avg `-0.0617` n `6`; index avg `0.0843` n `27`; metal avg `0.4893` n `21`; unknown avg `45.5065` n `1197`
- 24h: commodity avg `0.3067` n `13`; crypto_alt avg `-0.104` n `240`; crypto_major avg `-1.4532` n `8`; equity avg `0.0598` n `168`; fx avg `0.036` n `6`; index avg `0.0517` n `27`; metal avg `0.4677` n `21`; unknown avg `4.3399` n `1098`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0643`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0602`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0531`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0526`, n `668`, weak_sample_signal
