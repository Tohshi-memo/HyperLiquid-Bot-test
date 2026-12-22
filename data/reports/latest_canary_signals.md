# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T22:37:36.054292+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `5.5179` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `5.3181` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `4.4926` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.56` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0093` n `13`; crypto_alt avg `-0.6291` n `240`; crypto_major avg `-0.8943` n `8`; equity avg `-0.0748` n `188`; fx avg `0.0002` n `6`; index avg `-0.0058` n `27`; metal avg `0.001` n `21`; unknown avg `0.8958` n `1368`
- 1h: commodity avg `0.0305` n `13`; crypto_alt avg `1.1519` n `240`; crypto_major avg `0.9408` n `8`; equity avg `0.2027` n `188`; fx avg `-0.0119` n `6`; index avg `0.0161` n `27`; metal avg `0.0741` n `21`; unknown avg `1.3094` n `1347`
- 4h: commodity avg `-0.0096` n `13`; crypto_alt avg `4.5056` n `240`; crypto_major avg `5.5083` n `8`; equity avg `1.0157` n `188`; fx avg `-0.0179` n `6`; index avg `0.0772` n `27`; metal avg `0.1902` n `21`; unknown avg `10.1734` n `1188`
- 24h: commodity avg `0.7213` n `13`; crypto_alt avg `3.0149` n `240`; crypto_major avg `4.8831` n `8`; equity avg `-1.8382` n `188`; fx avg `0.0645` n `6`; index avg `-0.1625` n `27`; metal avg `-0.1685` n `21`; unknown avg `6.3172` n `1014`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1275`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0721`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
