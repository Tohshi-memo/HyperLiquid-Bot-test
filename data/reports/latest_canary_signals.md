# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T22:22:39.576473+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.5171` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.321` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.2958` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.5389` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0138` n `13`; crypto_alt avg `-0.1814` n `240`; crypto_major avg `-0.2903` n `8`; equity avg `-0.1612` n `169`; fx avg `-0.0068` n `6`; index avg `-0.0097` n `27`; metal avg `-0.0125` n `21`; unknown avg `-0.0062` n `1268`
- 1h: commodity avg `-0.0485` n `13`; crypto_alt avg `-0.9156` n `240`; crypto_major avg `-0.851` n `8`; equity avg `-0.3001` n `169`; fx avg `0.0071` n `6`; index avg `-0.0217` n `27`; metal avg `0.0747` n `21`; unknown avg `327.2022` n `1230`
- 4h: commodity avg `-0.0543` n `13`; crypto_alt avg `-2.1388` n `240`; crypto_major avg `-2.3501` n `8`; equity avg `-0.8112` n `169`; fx avg `-0.0042` n `6`; index avg `-0.0291` n `27`; metal avg `0.167` n `21`; unknown avg `-0.6305` n `1143`
- 24h: commodity avg `-0.8974` n `13`; crypto_alt avg `-7.4034` n `240`; crypto_major avg `-8.8063` n `8`; equity avg `-4.5264` n `169`; fx avg `0.0008` n `6`; index avg `-0.5172` n `27`; metal avg `0.2911` n `21`; unknown avg `31.0511` n `1025`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1222`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
