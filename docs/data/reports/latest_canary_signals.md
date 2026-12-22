# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T22:22:26.689677+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `6.7988` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `6.6203` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `5.4644` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.15` - Polymarket crypto volume is unusually high.
- 1h_crypto_metal_divergence: score `1.5468` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0117` n `13`; crypto_alt avg `0.5627` n `240`; crypto_major avg `0.4996` n `8`; equity avg `0.0349` n `188`; fx avg `-0.0057` n `6`; index avg `0.0082` n `27`; metal avg `-0.0103` n `21`; unknown avg `2.1783` n `1368`
- 1h: commodity avg `0.0008` n `13`; crypto_alt avg `1.7122` n `240`; crypto_major avg `1.605` n `8`; equity avg `0.3108` n `188`; fx avg `-0.0128` n `6`; index avg `0.0233` n `27`; metal avg `0.0582` n `21`; unknown avg `22.5751` n `1332`
- 4h: commodity avg `0.0142` n `13`; crypto_alt avg `5.5171` n `240`; crypto_major avg `6.813` n `8`; equity avg `1.3486` n `188`; fx avg `-0.0193` n `6`; index avg `0.1051` n `27`; metal avg `0.1927` n `21`; unknown avg `11.891` n `1184`
- 24h: commodity avg `0.7165` n `13`; crypto_alt avg `3.7889` n `240`; crypto_major avg `6.012` n `8`; equity avg `-1.7257` n `188`; fx avg `0.0604` n `6`; index avg `-0.1577` n `27`; metal avg `-0.1629` n `21`; unknown avg `7.1089` n `1014`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1345`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0688`, n `668`, weak_sample_signal
