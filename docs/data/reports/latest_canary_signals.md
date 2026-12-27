# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T15:45:08.174477+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0003` n `13`; crypto_alt avg `-0.0174` n `240`; crypto_major avg `-0.0484` n `8`; equity avg `-0.0157` n `206`; fx avg `0.0` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0041` n `21`; unknown avg `0.3007` n `1371`
- 1h: commodity avg `-0.0086` n `13`; crypto_alt avg `-0.0717` n `240`; crypto_major avg `-0.1122` n `8`; equity avg `0.0318` n `206`; fx avg `-0.0052` n `6`; index avg `0.007` n `27`; metal avg `0.0255` n `21`; unknown avg `-0.7718` n `1345`
- 4h: commodity avg `-0.0123` n `13`; crypto_alt avg `-0.1504` n `240`; crypto_major avg `-0.1263` n `8`; equity avg `0.0972` n `206`; fx avg `-0.0146` n `6`; index avg `0.0061` n `27`; metal avg `0.0311` n `21`; unknown avg `5.0857` n `1331`
- 24h: commodity avg `-0.0282` n `13`; crypto_alt avg `0.1371` n `240`; crypto_major avg `0.2322` n `8`; equity avg `0.4727` n `203`; fx avg `-0.0433` n `6`; index avg `0.0297` n `27`; metal avg `0.0718` n `21`; unknown avg `6.7976` n `1049`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
