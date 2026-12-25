# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T22:07:31.466715+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0145` n `13`; crypto_alt avg `0.1084` n `240`; crypto_major avg `0.4738` n `8`; equity avg `0.0317` n `198`; fx avg `0.0` n `6`; index avg `-0.0008` n `27`; metal avg `0.0025` n `21`; unknown avg `2.0337` n `1352`
- 1h: commodity avg `0.0249` n `13`; crypto_alt avg `0.5259` n `240`; crypto_major avg `1.0218` n `8`; equity avg `0.1213` n `198`; fx avg `0.0151` n `6`; index avg `0.0056` n `27`; metal avg `0.0167` n `21`; unknown avg `125.8643` n `1350`
- 4h: commodity avg `0.0883` n `13`; crypto_alt avg `0.8773` n `240`; crypto_major avg `1.3104` n `8`; equity avg `0.1266` n `198`; fx avg `0.0075` n `6`; index avg `0.0127` n `27`; metal avg `0.028` n `21`; unknown avg `97.2332` n `1188`
- 24h: commodity avg `0.1461` n `13`; crypto_alt avg `0.6357` n `240`; crypto_major avg `1.8529` n `8`; equity avg `-0.1339` n `198`; fx avg `-0.0286` n `6`; index avg `-0.0415` n `27`; metal avg `0.1092` n `21`; unknown avg `103.9054` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
