# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T20:52:29.411586+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.3559` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.2889` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.2686` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.5903` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0204` n `13`; crypto_alt avg `0.171` n `240`; crypto_major avg `-0.178` n `8`; equity avg `0.0937` n `169`; fx avg `-0.0023` n `6`; index avg `0.03` n `27`; metal avg `0.004` n `21`; unknown avg `39.8137` n `1270`
- 1h: commodity avg `-0.0083` n `13`; crypto_alt avg `-0.5832` n `240`; crypto_major avg `-0.9634` n `8`; equity avg `-0.7023` n `169`; fx avg `-0.0089` n `6`; index avg `-0.035` n `27`; metal avg `-0.051` n `21`; unknown avg `41.4309` n `1243`
- 4h: commodity avg `-0.0751` n `13`; crypto_alt avg `-1.7662` n `240`; crypto_major avg `-2.3437` n `8`; equity avg `-0.7534` n `169`; fx avg `-0.0349` n `6`; index avg `-0.0548` n `27`; metal avg `0.0122` n `21`; unknown avg `35.4575` n `1229`
- 24h: commodity avg `-0.774` n `13`; crypto_alt avg `-4.6` n `240`; crypto_major avg `-5.6999` n `8`; equity avg `-3.4669` n `169`; fx avg `0.016` n `6`; index avg `-0.4097` n `27`; metal avg `0.1907` n `21`; unknown avg `53.1947` n `1091`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1188`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
