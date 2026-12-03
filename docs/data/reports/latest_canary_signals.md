# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T11:46:23.965171+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.1232` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.7301` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.6201` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.8029` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0019` n `13`; crypto_alt avg `0.6145` n `240`; crypto_major avg `0.6334` n `8`; equity avg `0.3973` n `168`; fx avg `0.0061` n `6`; index avg `0.0473` n `27`; metal avg `0.1558` n `21`; unknown avg `18.8511` n `1265`
- 1h: commodity avg `-0.1256` n `13`; crypto_alt avg `-0.0247` n `240`; crypto_major avg `-0.3186` n `8`; equity avg `-0.4789` n `168`; fx avg `0.0305` n `6`; index avg `-0.031` n `27`; metal avg `-0.0343` n `21`; unknown avg `178.3019` n `1253`
- 4h: commodity avg `-0.2391` n `13`; crypto_alt avg `-1.6934` n `240`; crypto_major avg `-2.8592` n `8`; equity avg `-1.0563` n `168`; fx avg `-0.018` n `6`; index avg `-0.1291` n `27`; metal avg `0.264` n `21`; unknown avg `1.0614` n `1083`
- 24h: commodity avg `-0.6737` n `13`; crypto_alt avg `-5.344` n `240`; crypto_major avg `-8.3844` n `8`; equity avg `1.1981` n `168`; fx avg `-0.2798` n `6`; index avg `0.0281` n `27`; metal avg `0.978` n `21`; unknown avg `216.1843` n `997`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0622`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0617`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0599`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0523`, n `668`, weak_sample_signal
