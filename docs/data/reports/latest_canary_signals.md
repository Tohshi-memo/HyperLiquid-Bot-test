# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T21:37:46.268403+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0095` n `13`; crypto_alt avg `0.0328` n `240`; crypto_major avg `0.0741` n `8`; equity avg `0.0573` n `196`; fx avg `-0.0016` n `6`; index avg `0.0084` n `27`; metal avg `0.0049` n `21`; unknown avg `-0.0324` n `1358`
- 1h: commodity avg `-0.0722` n `13`; crypto_alt avg `-0.1673` n `240`; crypto_major avg `-0.4372` n `8`; equity avg `0.3865` n `196`; fx avg `-0.0199` n `6`; index avg `0.0496` n `27`; metal avg `0.0304` n `21`; unknown avg `4.804` n `1184`
- 4h: commodity avg `0.0057` n `13`; crypto_alt avg `0.5379` n `240`; crypto_major avg `0.4469` n `8`; equity avg `1.363` n `196`; fx avg `0.0137` n `6`; index avg `0.1373` n `27`; metal avg `0.1609` n `21`; unknown avg `2.3174` n `1172`
- 24h: commodity avg `-0.7742` n `13`; crypto_alt avg `-0.2273` n `240`; crypto_major avg `-1.3863` n `8`; equity avg `1.4935` n `195`; fx avg `-0.0721` n `6`; index avg `0.1905` n `27`; metal avg `0.3794` n `21`; unknown avg `2.9748` n `1106`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1378`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
