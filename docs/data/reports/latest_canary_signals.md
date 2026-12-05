# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T01:52:29.123757+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-8.1477` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-8.0983` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `8.0808` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-6.8642` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `-2.1203` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `2.0956` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_commodity_crypto_divergence: score `-2.0025` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_equity_divergence: score `-1.9281` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0415` n `13`; crypto_alt avg `-0.9226` n `240`; crypto_major avg `-1.0762` n `8`; equity avg `-0.0216` n `169`; fx avg `0.0049` n `6`; index avg `-0.0028` n `27`; metal avg `0.0204` n `21`; unknown avg `-0.1065` n `1270`
- 1h: commodity avg `-0.11` n `13`; crypto_alt avg `-1.502` n `240`; crypto_major avg `-2.1125` n `8`; equity avg `-0.1844` n `169`; fx avg `0.0156` n `6`; index avg `-0.0169` n `27`; metal avg `0.0078` n `21`; unknown avg `18.4503` n `1256`
- 4h: commodity avg `-0.1651` n `13`; crypto_alt avg `-9.351` n `240`; crypto_major avg `-8.2634` n `8`; equity avg `-1.3992` n `169`; fx avg `-0.0045` n `6`; index avg `-0.1826` n `27`; metal avg `-0.1157` n `21`; unknown avg `167.8269` n `1222`
- 24h: commodity avg `-1.0712` n `13`; crypto_alt avg `-14.5967` n `240`; crypto_major avg `-14.8583` n `8`; equity avg `-6.2659` n `169`; fx avg `0.0278` n `6`; index avg `-0.7004` n `27`; metal avg `0.1522` n `21`; unknown avg `11.3897` n `1015`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1385`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.1012`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
