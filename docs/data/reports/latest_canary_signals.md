# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T09:22:40.999971+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1679` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0312` n `13`; crypto_alt avg `-0.0445` n `240`; crypto_major avg `0.2671` n `8`; equity avg `0.1182` n `169`; fx avg `0.0151` n `6`; index avg `0.0086` n `27`; metal avg `-0.0162` n `21`; unknown avg `5.9499` n `1272`
- 1h: commodity avg `0.0199` n `13`; crypto_alt avg `-0.7411` n `240`; crypto_major avg `-0.7205` n `8`; equity avg `-0.2184` n `169`; fx avg `0.042` n `6`; index avg `-0.0056` n `27`; metal avg `-0.0869` n `21`; unknown avg `5.9915` n `1250`
- 4h: commodity avg `-0.1964` n `13`; crypto_alt avg `-0.5908` n `240`; crypto_major avg `-1.2117` n `8`; equity avg `-0.4863` n `169`; fx avg `-0.033` n `6`; index avg `-0.0438` n `27`; metal avg `-0.3894` n `21`; unknown avg `73.2191` n `1124`
- 24h: commodity avg `-0.3597` n `13`; crypto_alt avg `0.9997` n `240`; crypto_major avg `0.0912` n `8`; equity avg `1.8089` n `169`; fx avg `-0.0046` n `6`; index avg `0.075` n `27`; metal avg `-0.2071` n `21`; unknown avg `10.8798` n `1066`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1468`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0588`, n `668`, weak_sample_signal
