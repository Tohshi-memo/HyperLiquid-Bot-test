# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T06:37:28.871561+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0225` n `13`; crypto_alt avg `-0.0854` n `239`; crypto_major avg `-0.052` n `8`; equity avg `-0.1445` n `168`; fx avg `0.0117` n `6`; index avg `-0.01` n `27`; metal avg `0.0691` n `21`; unknown avg `0.6154` n `1263`
- 1h: commodity avg `0.11` n `13`; crypto_alt avg `-0.2165` n `239`; crypto_major avg `-0.3537` n `8`; equity avg `-0.521` n `168`; fx avg `0.028` n `6`; index avg `-0.0473` n `27`; metal avg `0.067` n `21`; unknown avg `1.0234` n `1241`
- 4h: commodity avg `0.3478` n `13`; crypto_alt avg `-0.4927` n `239`; crypto_major avg `-0.4367` n `8`; equity avg `-1.2802` n `168`; fx avg `0.029` n `6`; index avg `-0.1234` n `27`; metal avg `0.1876` n `21`; unknown avg `1.2524` n `1223`
- 24h: commodity avg `-0.2107` n `13`; crypto_alt avg `2.1476` n `239`; crypto_major avg `1.2789` n `8`; equity avg `0.8521` n `168`; fx avg `-0.0828` n `6`; index avg `0.0781` n `27`; metal avg `-0.291` n `21`; unknown avg `53.5012` n `1039`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.051`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0493`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0479`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0435`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `-0.0416`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0379`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0372`, n `668`, weak_sample_signal
