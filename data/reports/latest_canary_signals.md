# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T15:46:55.912792+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0647` n `13`; crypto_alt avg `-0.0805` n `240`; crypto_major avg `-0.1599` n `8`; equity avg `-0.0208` n `198`; fx avg `-0.005` n `6`; index avg `0.0036` n `27`; metal avg `0.011` n `21`; unknown avg `0.3589` n `1366`
- 1h: commodity avg `0.0393` n `13`; crypto_alt avg `0.0776` n `240`; crypto_major avg `0.1262` n `8`; equity avg `-0.0057` n `198`; fx avg `0.0205` n `6`; index avg `0.0151` n `27`; metal avg `0.0406` n `21`; unknown avg `3.568` n `1348`
- 4h: commodity avg `-0.2528` n `13`; crypto_alt avg `0.8323` n `240`; crypto_major avg `1.2144` n `8`; equity avg `0.2883` n `198`; fx avg `0.0535` n `6`; index avg `0.0441` n `27`; metal avg `0.0066` n `21`; unknown avg `6.1803` n `1334`
- 24h: commodity avg `-0.4164` n `13`; crypto_alt avg `3.4858` n `240`; crypto_major avg `4.303` n `8`; equity avg `2.5338` n `197`; fx avg `0.08` n `6`; index avg `0.193` n `27`; metal avg `0.7517` n `21`; unknown avg `26.887` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1285`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1234`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0771`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0668`, n `668`, weak_sample_signal
