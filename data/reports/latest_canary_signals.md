# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T13:22:26.162164+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0422` n `13`; crypto_alt avg `-0.0541` n `240`; crypto_major avg `-0.1263` n `8`; equity avg `0.0343` n `169`; fx avg `0.0011` n `6`; index avg `0.0023` n `27`; metal avg `0.0297` n `21`; unknown avg `161.8788` n `1265`
- 1h: commodity avg `-0.0175` n `13`; crypto_alt avg `-0.3411` n `240`; crypto_major avg `-0.4168` n `8`; equity avg `-0.1191` n `169`; fx avg `-0.018` n `6`; index avg `-0.015` n `27`; metal avg `0.0154` n `21`; unknown avg `0.088` n `1255`
- 4h: commodity avg `-0.2972` n `13`; crypto_alt avg `0.2335` n `240`; crypto_major avg `0.8922` n `8`; equity avg `0.7237` n `169`; fx avg `-0.0401` n `6`; index avg `0.0813` n `27`; metal avg `0.0873` n `21`; unknown avg `-0.1779` n `1227`
- 24h: commodity avg `-0.6853` n `13`; crypto_alt avg `0.1844` n `240`; crypto_major avg `1.6364` n `8`; equity avg `0.0918` n `169`; fx avg `-0.0217` n `6`; index avg `-0.1145` n `27`; metal avg `-0.8701` n `21`; unknown avg `336.1701` n `1094`

## Correlations

- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0755`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0659`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.059`, n `668`, weak_sample_signal
