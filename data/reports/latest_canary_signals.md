# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T00:52:30.570361+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0094` n `13`; crypto_alt avg `0.2338` n `240`; crypto_major avg `0.1944` n `8`; equity avg `-0.002` n `198`; fx avg `-0.0013` n `6`; index avg `-0.0006` n `27`; metal avg `0.0013` n `21`; unknown avg `1.088` n `1374`
- 1h: commodity avg `-0.0053` n `13`; crypto_alt avg `0.3709` n `240`; crypto_major avg `0.0932` n `8`; equity avg `-0.0266` n `198`; fx avg `0.0069` n `6`; index avg `0.0012` n `27`; metal avg `-0.0545` n `21`; unknown avg `0.1849` n `1324`
- 4h: commodity avg `-0.0549` n `13`; crypto_alt avg `1.1229` n `240`; crypto_major avg `0.8352` n `8`; equity avg `0.0923` n `198`; fx avg `0.0358` n `6`; index avg `0.0059` n `27`; metal avg `-0.0396` n `21`; unknown avg `150.0089` n `1146`
- 24h: commodity avg `0.0678` n `13`; crypto_alt avg `0.6484` n `240`; crypto_major avg `0.6889` n `8`; equity avg `-0.3445` n `198`; fx avg `0.0053` n `6`; index avg `-0.0412` n `27`; metal avg `0.036` n `21`; unknown avg `160.057` n `1076`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0717`, n `668`, weak_sample_signal
