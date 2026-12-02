# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T13:52:42.752959+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0351` n `13`; crypto_alt avg `0.1247` n `240`; crypto_major avg `0.0679` n `8`; equity avg `-0.115` n `168`; fx avg `0.0002` n `6`; index avg `-0.009` n `27`; metal avg `0.0641` n `21`; unknown avg `3.7363` n `1267`
- 1h: commodity avg `-0.1509` n `13`; crypto_alt avg `0.2833` n `240`; crypto_major avg `-0.0028` n `8`; equity avg `0.2029` n `168`; fx avg `-0.02` n `6`; index avg `0.0134` n `27`; metal avg `0.4124` n `21`; unknown avg `7.8682` n `1257`
- 4h: commodity avg `-0.2142` n `13`; crypto_alt avg `1.113` n `240`; crypto_major avg `0.4341` n `8`; equity avg `0.9131` n `168`; fx avg `-0.0243` n `6`; index avg `0.0974` n `27`; metal avg `0.6145` n `21`; unknown avg `124.0825` n `1203`
- 24h: commodity avg `0.5538` n `13`; crypto_alt avg `0.0396` n `240`; crypto_major avg `-0.9486` n `8`; equity avg `0.0942` n `168`; fx avg `0.0515` n `6`; index avg `0.0514` n `27`; metal avg `0.486` n `21`; unknown avg `4.4399` n `1100`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0642`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0536`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0533`, n `668`, weak_sample_signal
