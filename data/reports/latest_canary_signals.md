# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T15:22:32.414290+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.3858` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.3741` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.372` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.29` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-2.1826` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `-1.562` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.5381` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0046` n `13`; crypto_alt avg `0.2278` n `240`; crypto_major avg `0.1511` n `8`; equity avg `0.0421` n `169`; fx avg `0.0098` n `6`; index avg `0.0052` n `27`; metal avg `0.0194` n `21`; unknown avg `3.1872` n `1269`
- 1h: commodity avg `0.0264` n `13`; crypto_alt avg `-1.2351` n `240`; crypto_major avg `-1.5562` n `8`; equity avg `-0.2153` n `169`; fx avg `0.0241` n `6`; index avg `-0.0181` n `27`; metal avg `0.0058` n `21`; unknown avg `3.8651` n `1255`
- 4h: commodity avg `-0.025` n `13`; crypto_alt avg `-2.0488` n `240`; crypto_major avg `-2.397` n `8`; equity avg `-0.2144` n `169`; fx avg `0.011` n `6`; index avg `-0.0112` n `27`; metal avg `-0.0229` n `21`; unknown avg `166.186` n `1241`
- 24h: commodity avg `-0.0448` n `13`; crypto_alt avg `-12.2284` n `240`; crypto_major avg `-12.8608` n `8`; equity avg `-0.8134` n `169`; fx avg `-0.0082` n `6`; index avg `-0.115` n `27`; metal avg `0.2227` n `21`; unknown avg `187.1259` n `1073`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.107`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1048`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
