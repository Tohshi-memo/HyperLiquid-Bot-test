# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T20:42:20.099339+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0169` n `13`; crypto_alt avg `0.0904` n `240`; crypto_major avg `0.1318` n `8`; equity avg `0.0061` n `198`; fx avg `0.0007` n `6`; index avg `0.0014` n `27`; metal avg `-0.0011` n `21`; unknown avg `8.8407` n `1374`
- 1h: commodity avg `0.0377` n `13`; crypto_alt avg `0.0522` n `240`; crypto_major avg `-0.021` n `8`; equity avg `0.0042` n `198`; fx avg `-0.0039` n `6`; index avg `0.0032` n `27`; metal avg `0.0028` n `21`; unknown avg `30.7231` n `1344`
- 4h: commodity avg `-0.0208` n `13`; crypto_alt avg `0.1472` n `240`; crypto_major avg `0.0758` n `8`; equity avg `0.013` n `198`; fx avg `-0.0113` n `6`; index avg `0.0103` n `27`; metal avg `-0.0165` n `21`; unknown avg `26.3724` n `1342`
- 24h: commodity avg `0.1089` n `13`; crypto_alt avg `0.8053` n `240`; crypto_major avg `1.5846` n `8`; equity avg `-0.0912` n `198`; fx avg `-0.0368` n `6`; index avg `-0.036` n `27`; metal avg `0.1121` n `21`; unknown avg `48.2561` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
