# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T06:07:38.924593+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0319` n `13`; crypto_alt avg `-0.1017` n `240`; crypto_major avg `-0.0184` n `8`; equity avg `-0.0504` n `188`; fx avg `-0.015` n `6`; index avg `0.0006` n `27`; metal avg `-0.0172` n `21`; unknown avg `0.1033` n `1330`
- 1h: commodity avg `0.0208` n `13`; crypto_alt avg `-0.2833` n `240`; crypto_major avg `-0.1445` n `8`; equity avg `-0.2308` n `188`; fx avg `0.0143` n `6`; index avg `-0.0119` n `27`; metal avg `0.0354` n `21`; unknown avg `0.1791` n `1328`
- 4h: commodity avg `-0.0175` n `13`; crypto_alt avg `-0.3271` n `240`; crypto_major avg `-0.0409` n `8`; equity avg `-0.1261` n `188`; fx avg `-0.0574` n `6`; index avg `-0.0044` n `27`; metal avg `-0.2648` n `21`; unknown avg `0.0209` n `1316`
- 24h: commodity avg `0.5086` n `13`; crypto_alt avg `1.7244` n `240`; crypto_major avg `3.377` n `8`; equity avg `-1.4249` n `188`; fx avg `-0.0022` n `6`; index avg `-0.0761` n `27`; metal avg `-0.275` n `21`; unknown avg `3.9412` n `1016`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1286`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0712`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0677`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0661`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0647`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
