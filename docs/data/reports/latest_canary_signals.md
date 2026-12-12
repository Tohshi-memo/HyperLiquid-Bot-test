# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T11:07:35.414169+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0067` n `13`; crypto_alt avg `-0.0409` n `240`; crypto_major avg `0.0129` n `8`; equity avg `0.0138` n `169`; fx avg `-0.0014` n `6`; index avg `0.0013` n `27`; metal avg `0.0019` n `21`; unknown avg `2.0642` n `1263`
- 1h: commodity avg `0.0241` n `13`; crypto_alt avg `-0.0181` n `240`; crypto_major avg `0.0928` n `8`; equity avg `0.0184` n `169`; fx avg `-0.0067` n `6`; index avg `-0.0019` n `27`; metal avg `-0.0081` n `21`; unknown avg `1.1221` n `1263`
- 4h: commodity avg `0.0861` n `13`; crypto_alt avg `-0.3055` n `240`; crypto_major avg `0.0803` n `8`; equity avg `-0.0227` n `169`; fx avg `-0.008` n `6`; index avg `-0.0002` n `27`; metal avg `-0.0258` n `21`; unknown avg `1.3427` n `1221`
- 24h: commodity avg `-0.5625` n `13`; crypto_alt avg `-0.2203` n `240`; crypto_major avg `0.9591` n `8`; equity avg `0.4681` n `169`; fx avg `-0.1286` n `6`; index avg `0.121` n `27`; metal avg `-0.0686` n `21`; unknown avg `5.4761` n `1113`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1686`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
