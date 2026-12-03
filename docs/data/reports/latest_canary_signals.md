# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T13:07:31.778555+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-4.5587` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `4.0408` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.9255` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-3.0597` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0645` n `13`; crypto_alt avg `0.8171` n `240`; crypto_major avg `0.6928` n `8`; equity avg `0.6201` n `168`; fx avg `-0.0051` n `6`; index avg `0.0611` n `27`; metal avg `0.0364` n `21`; unknown avg `0.1873` n `1247`
- 1h: commodity avg `0.0335` n `13`; crypto_alt avg `0.2542` n `240`; crypto_major avg `-0.4099` n `8`; equity avg `0.1683` n `168`; fx avg `-0.0084` n `6`; index avg `0.0125` n `27`; metal avg `0.1585` n `21`; unknown avg `3.6964` n `1245`
- 4h: commodity avg `-0.19` n `13`; crypto_alt avg `-1.9971` n `240`; crypto_major avg `-4.1155` n `8`; equity avg `-1.0558` n `168`; fx avg `-0.0021` n `6`; index avg `-0.0747` n `27`; metal avg `0.4432` n `21`; unknown avg `315.2452` n `1111`
- 24h: commodity avg `-0.575` n `13`; crypto_alt avg `-5.4986` n `240`; crypto_major avg `-9.397` n `8`; equity avg `0.9311` n `168`; fx avg `-0.256` n `6`; index avg `0.0395` n `27`; metal avg `1.0618` n `21`; unknown avg `167.3322` n `993`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0529`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0519`, n `668`, weak_sample_signal
