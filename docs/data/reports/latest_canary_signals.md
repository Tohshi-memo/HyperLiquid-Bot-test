# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T15:37:24.962067+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.8708` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-3.8657` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.8604` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-3.241` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.27` - Polymarket crypto volume is unusually high.
- 1h_crypto_metal_divergence: score `-1.7938` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.7493` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0138` n `13`; crypto_alt avg `-0.7995` n `240`; crypto_major avg `-0.7751` n `8`; equity avg `-0.2461` n `169`; fx avg `0.004` n `6`; index avg `-0.0265` n `27`; metal avg `-0.016` n `21`; unknown avg `39.6892` n `1263`
- 1h: commodity avg `-0.0011` n `13`; crypto_alt avg `-1.8015` n `240`; crypto_major avg `-1.7984` n `8`; equity avg `-0.4963` n `169`; fx avg `0.0276` n `6`; index avg `-0.0491` n `27`; metal avg `-0.0046` n `21`; unknown avg `2.2754` n `1249`
- 4h: commodity avg `-0.0444` n `13`; crypto_alt avg `-3.1686` n `240`; crypto_major avg `-3.9152` n `8`; equity avg `-0.6742` n `169`; fx avg `0.0101` n `6`; index avg `-0.0548` n `27`; metal avg `-0.0495` n `21`; unknown avg `182.2534` n `1231`
- 24h: commodity avg `-0.0819` n `13`; crypto_alt avg `-12.8117` n `240`; crypto_major avg `-13.5324` n `8`; equity avg `-1.3234` n `169`; fx avg `-0.0078` n `6`; index avg `-0.1746` n `27`; metal avg `0.1137` n `21`; unknown avg `189.011` n `1065`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
