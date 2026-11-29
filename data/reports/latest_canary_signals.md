# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T23:07:25.422116+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.6341` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.6173` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.5298` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.7645` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.1634` n `13`; crypto_alt avg `-0.3109` n `239`; crypto_major avg `-0.2544` n `8`; equity avg `-0.043` n `168`; fx avg `-0.0182` n `6`; index avg `-0.0193` n `27`; metal avg `0.0695` n `21`; unknown avg `178.8309` n `1243`
- 1h: commodity avg `-0.1141` n `13`; crypto_alt avg `-0.8313` n `239`; crypto_major avg `-0.8165` n `8`; equity avg `-0.2771` n `168`; fx avg `-0.0409` n `6`; index avg `-0.0392` n `27`; metal avg `0.0572` n `21`; unknown avg `43.7316` n `1211`
- 4h: commodity avg `-0.1632` n `13`; crypto_alt avg `-2.4913` n `239`; crypto_major avg `-2.693` n `8`; equity avg `-0.9285` n `168`; fx avg `0.0144` n `6`; index avg `-0.0757` n `27`; metal avg `-0.0589` n `21`; unknown avg `88.455` n `1157`
- 24h: commodity avg `-0.2527` n `13`; crypto_alt avg `-1.301` n `239`; crypto_major avg `-0.7128` n `8`; equity avg `0.8455` n `168`; fx avg `0.0136` n `6`; index avg `0.0968` n `27`; metal avg `0.0013` n `20`; unknown avg `228.6699` n `994`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1487`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1454`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1198`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1185`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0629`, n `668`, weak_sample_signal
