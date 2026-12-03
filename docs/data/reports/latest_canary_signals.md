# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T12:22:26.981090+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-4.7942` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `4.3347` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-4.3195` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.5164` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.2367` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0388` n `13`; crypto_alt avg `-0.3597` n `240`; crypto_major avg `-0.3522` n `8`; equity avg `-0.2671` n `168`; fx avg `0.0014` n `6`; index avg `-0.0362` n `27`; metal avg `0.085` n `21`; unknown avg `0.003` n `1257`
- 1h: commodity avg `-0.0718` n `13`; crypto_alt avg `-0.4595` n `240`; crypto_major avg `-1.2925` n `8`; equity avg `-0.9669` n `168`; fx avg `-0.0141` n `6`; index avg `-0.0558` n `27`; metal avg `-0.0564` n `21`; unknown avg `0.7792` n `1239`
- 4h: commodity avg `-0.1954` n `13`; crypto_alt avg `-2.7461` n `240`; crypto_major avg `-4.5149` n `8`; equity avg `-1.9985` n `168`; fx avg `-0.0215` n `6`; index avg `-0.1802` n `27`; metal avg `0.2793` n `21`; unknown avg `355.6437` n `1111`
- 24h: commodity avg `-0.6952` n `13`; crypto_alt avg `-6.2499` n `240`; crypto_major avg `-9.7915` n `8`; equity avg `0.2601` n `168`; fx avg `-0.2828` n `6`; index avg `-0.0352` n `27`; metal avg `0.9094` n `21`; unknown avg `266.0582` n `1005`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0686`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0599`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.058`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0523`, n `668`, weak_sample_signal
