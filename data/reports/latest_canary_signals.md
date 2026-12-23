# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T11:22:33.318193+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0128` n `13`; crypto_alt avg `0.0089` n `240`; crypto_major avg `0.0154` n `8`; equity avg `-0.1146` n `188`; fx avg `-0.0061` n `6`; index avg `-0.0146` n `27`; metal avg `-0.0009` n `21`; unknown avg `-0.1151` n `1376`
- 1h: commodity avg `0.0288` n `13`; crypto_alt avg `-0.2802` n `240`; crypto_major avg `-0.2116` n `8`; equity avg `-0.0876` n `188`; fx avg `-0.0373` n `6`; index avg `0.0032` n `27`; metal avg `0.06` n `21`; unknown avg `0.3371` n `1352`
- 4h: commodity avg `-0.3331` n `13`; crypto_alt avg `-0.0517` n `240`; crypto_major avg `-0.3623` n `8`; equity avg `0.1278` n `188`; fx avg `-0.0238` n `6`; index avg `0.0181` n `27`; metal avg `0.1975` n `21`; unknown avg `1.8875` n `1304`
- 24h: commodity avg `-0.4477` n `13`; crypto_alt avg `1.2167` n `240`; crypto_major avg `2.0918` n `8`; equity avg `-0.0519` n `188`; fx avg `-0.0472` n `6`; index avg `0.087` n `27`; metal avg `0.2672` n `21`; unknown avg `3.522` n `1078`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1748`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0628`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0605`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.054`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0538`, n `668`, weak_sample_signal
