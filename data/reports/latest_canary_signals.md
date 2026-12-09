# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T02:07:34.990131+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.82` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0738` n `13`; crypto_alt avg `-0.0799` n `240`; crypto_major avg `-0.0831` n `8`; equity avg `0.0723` n `169`; fx avg `0.0033` n `6`; index avg `0.0159` n `27`; metal avg `0.0655` n `21`; unknown avg `3.6551` n `1260`
- 1h: commodity avg `0.0669` n `13`; crypto_alt avg `-0.0239` n `240`; crypto_major avg `0.3084` n `8`; equity avg `0.2817` n `169`; fx avg `-0.0088` n `6`; index avg `0.0384` n `27`; metal avg `0.1421` n `21`; unknown avg `3.9926` n `1262`
- 4h: commodity avg `-0.0391` n `13`; crypto_alt avg `-0.1547` n `240`; crypto_major avg `0.1132` n `8`; equity avg `-0.2479` n `169`; fx avg `0.0096` n `6`; index avg `-0.0071` n `27`; metal avg `-0.0965` n `21`; unknown avg `3.4667` n `1194`
- 24h: commodity avg `0.2736` n `13`; crypto_alt avg `0.4118` n `240`; crypto_major avg `0.9165` n `8`; equity avg `-0.3275` n `169`; fx avg `0.1416` n `6`; index avg `0.0703` n `27`; metal avg `-0.5087` n `21`; unknown avg `0.7452` n `1080`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.167`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1235`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
