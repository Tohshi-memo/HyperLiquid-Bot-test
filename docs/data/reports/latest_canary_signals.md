# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T15:52:30.340737+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.0046` n `13`; crypto_alt avg `0.0686` n `240`; crypto_major avg `0.0669` n `8`; equity avg `-0.0152` n `206`; fx avg `0.0` n `6`; index avg `-0.002` n `27`; metal avg `-0.004` n `21`; unknown avg `0.2338` n `1371`
- 1h: commodity avg `-0.0036` n `13`; crypto_alt avg `0.0145` n `240`; crypto_major avg `0.003` n `8`; equity avg `0.0322` n `206`; fx avg `-0.0052` n `6`; index avg `0.0057` n `27`; metal avg `0.0256` n `21`; unknown avg `-0.8058` n `1345`
- 4h: commodity avg `-0.0073` n `13`; crypto_alt avg `-0.0649` n `240`; crypto_major avg `-0.0112` n `8`; equity avg `0.0978` n `206`; fx avg `-0.0146` n `6`; index avg `0.0048` n `27`; metal avg `0.0312` n `21`; unknown avg `5.067` n `1331`
- 24h: commodity avg `-0.0232` n `13`; crypto_alt avg `0.2246` n `240`; crypto_major avg `0.3479` n `8`; equity avg `0.4726` n `203`; fx avg `-0.0433` n `6`; index avg `0.0284` n `27`; metal avg `0.0719` n `21`; unknown avg `6.7825` n `1049`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
