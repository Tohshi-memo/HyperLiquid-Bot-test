# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T08:37:25.040188+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `3.7434` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.6586` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-3.6387` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-3.4329` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.026` n `13`; crypto_alt avg `-0.1161` n `240`; crypto_major avg `-0.2159` n `8`; equity avg `-0.1997` n `168`; fx avg `-0.0124` n `6`; index avg `-0.0259` n `27`; metal avg `-0.1035` n `21`; unknown avg `1.4065` n `1265`
- 1h: commodity avg `-0.0729` n `13`; crypto_alt avg `0.137` n `240`; crypto_major avg `-0.0791` n `8`; equity avg `-0.0093` n `168`; fx avg `-0.0353` n `6`; index avg `-0.0188` n `27`; metal avg `-0.1691` n `21`; unknown avg `0.6713` n `1201`
- 4h: commodity avg `-0.1617` n `13`; crypto_alt avg `-3.0522` n `240`; crypto_major avg `-3.8203` n `8`; equity avg `-0.3874` n `168`; fx avg `0.0476` n `6`; index avg `-0.0769` n `27`; metal avg `-0.1816` n `21`; unknown avg `0.0124` n `1167`
- 24h: commodity avg `-0.397` n `13`; crypto_alt avg `-3.8325` n `240`; crypto_major avg `-6.1612` n `8`; equity avg `2.44` n `168`; fx avg `-0.2242` n `6`; index avg `0.1639` n `27`; metal avg `0.6549` n `21`; unknown avg `285.9032` n `965`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0588`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0533`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0496`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0459`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0453`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0446`, n `668`, weak_sample_signal
