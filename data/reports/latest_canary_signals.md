# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T07:07:29.568913+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.038` n `13`; crypto_alt avg `0.0036` n `240`; crypto_major avg `-0.0791` n `8`; equity avg `-0.1147` n `168`; fx avg `-0.0028` n `6`; index avg `-0.007` n `27`; metal avg `-0.131` n `21`; unknown avg `-0.0095` n `1253`
- 1h: commodity avg `-0.042` n `13`; crypto_alt avg `-0.0363` n `240`; crypto_major avg `-0.1998` n `8`; equity avg `-0.0544` n `168`; fx avg `0.0128` n `6`; index avg `0.015` n `27`; metal avg `0.0103` n `21`; unknown avg `97.1398` n `1252`
- 4h: commodity avg `0.0551` n `13`; crypto_alt avg `0.1711` n `240`; crypto_major avg `0.0546` n `8`; equity avg `-0.347` n `168`; fx avg `0.0162` n `6`; index avg `-0.0651` n `27`; metal avg `0.298` n `21`; unknown avg `8.3952` n `1220`
- 24h: commodity avg `0.9708` n `13`; crypto_alt avg `-0.8362` n `240`; crypto_major avg `-0.8132` n `8`; equity avg `0.6563` n `168`; fx avg `0.0014` n `6`; index avg `0.0856` n `27`; metal avg `-0.205` n `21`; unknown avg `7.2996` n `1100`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0552`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0498`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0477`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0474`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0402`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0396`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0374`, n `668`, weak_sample_signal
