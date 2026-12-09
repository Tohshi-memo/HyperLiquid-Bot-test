# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T00:07:25.584569+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.09` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0187` n `13`; crypto_alt avg `0.0113` n `240`; crypto_major avg `0.0525` n `8`; equity avg `0.0364` n `169`; fx avg `0.039` n `6`; index avg `-0.0159` n `27`; metal avg `0.0025` n `21`; unknown avg `0.2731` n `1248`
- 1h: commodity avg `-0.0325` n `13`; crypto_alt avg `-0.1551` n `240`; crypto_major avg `-0.1612` n `8`; equity avg `-0.4429` n `169`; fx avg `0.0382` n `6`; index avg `-0.0674` n `27`; metal avg `-0.0384` n `21`; unknown avg `20.3809` n `1246`
- 4h: commodity avg `-0.035` n `13`; crypto_alt avg `-0.5881` n `240`; crypto_major avg `-0.7146` n `8`; equity avg `-0.7576` n `169`; fx avg `0.0237` n `6`; index avg `-0.1101` n `27`; metal avg `-0.1247` n `21`; unknown avg `0.3275` n `1151`
- 24h: commodity avg `0.2807` n `13`; crypto_alt avg `0.6545` n `240`; crypto_major avg `0.2312` n `8`; equity avg `0.3617` n `169`; fx avg `0.1653` n `6`; index avg `0.1396` n `27`; metal avg `-0.3502` n `21`; unknown avg `0.4951` n `1080`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1569`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1269`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1014`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
