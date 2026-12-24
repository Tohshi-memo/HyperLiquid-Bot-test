# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T13:37:31.567583+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0238` n `13`; crypto_alt avg `-0.0605` n `240`; crypto_major avg `0.1481` n `8`; equity avg `0.0262` n `198`; fx avg `0.0055` n `6`; index avg `0.0041` n `27`; metal avg `0.0458` n `21`; unknown avg `0.5241` n `1364`
- 1h: commodity avg `-0.0283` n `13`; crypto_alt avg `0.0067` n `240`; crypto_major avg `0.325` n `8`; equity avg `-0.0131` n `198`; fx avg `-0.0013` n `6`; index avg `0.0132` n `27`; metal avg `0.0663` n `21`; unknown avg `1.4499` n `1346`
- 4h: commodity avg `0.0274` n `13`; crypto_alt avg `0.1728` n `240`; crypto_major avg `0.0869` n `8`; equity avg `0.0919` n `198`; fx avg `0.0474` n `6`; index avg `0.0357` n `27`; metal avg `-0.0384` n `21`; unknown avg `1.1337` n `1336`
- 24h: commodity avg `-0.5387` n `13`; crypto_alt avg `2.5233` n `240`; crypto_major avg `3.2803` n `8`; equity avg `2.3217` n `197`; fx avg `0.022` n `6`; index avg `0.1644` n `27`; metal avg `0.6777` n `21`; unknown avg `25.4586` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1284`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1258`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
