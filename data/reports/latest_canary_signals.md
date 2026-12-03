# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T05:37:43.983511+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.9792` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-2.6385` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.4801` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.197` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `1.9676` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-1.847` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `-1.6268` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.056` n `13`; crypto_alt avg `-0.2857` n `240`; crypto_major avg `-0.4753` n `8`; equity avg `-0.1721` n `168`; fx avg `0.0082` n `6`; index avg `-0.0109` n `27`; metal avg `0.0135` n `21`; unknown avg `0.018` n `1265`
- 1h: commodity avg `-0.1142` n `13`; crypto_alt avg `-1.4654` n `240`; crypto_major avg `-1.9765` n `8`; equity avg `-0.3497` n `168`; fx avg `0.0383` n `6`; index avg `-0.0089` n `27`; metal avg `-0.1295` n `21`; unknown avg `11.1818` n `1249`
- 4h: commodity avg `-0.1957` n `13`; crypto_alt avg `-1.2495` n `240`; crypto_major avg `-2.3927` n `8`; equity avg `0.5865` n `168`; fx avg `-0.0663` n `6`; index avg `0.0874` n `27`; metal avg `0.2458` n `21`; unknown avg `165.1002` n `1225`
- 24h: commodity avg `-0.2498` n `13`; crypto_alt avg `-1.7804` n `240`; crypto_major avg `-3.9644` n `8`; equity avg `2.2261` n `168`; fx avg `-0.1709` n `6`; index avg `0.2046` n `27`; metal avg `0.8476` n `21`; unknown avg `236.5607` n `966`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0603`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0584`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0566`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0524`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0435`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0432`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0431`, n `668`, weak_sample_signal
