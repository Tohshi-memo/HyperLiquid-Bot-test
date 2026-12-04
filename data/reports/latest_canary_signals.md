# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T23:30:16.740655+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-7.8049` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `7.7675` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-7.763` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `-5.7581` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `5.7135` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-5.6693` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `-5.5924` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `-4.9032` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0019` n `13`; crypto_alt avg `-0.0588` n `240`; crypto_major avg `0.185` n `8`; equity avg `-0.0785` n `169`; fx avg `-0.0144` n `6`; index avg `-0.0046` n `27`; metal avg `0.0202` n `21`; unknown avg `-0.0184` n `1268`
- 1h: commodity avg `-0.0771` n `13`; crypto_alt avg `-7.4436` n `240`; crypto_major avg `-5.8352` n `8`; equity avg `-0.932` n `169`; fx avg `-0.0595` n `6`; index avg `-0.1217` n `27`; metal avg `-0.2428` n `21`; unknown avg `4.4062` n `1246`
- 4h: commodity avg `-0.1762` n `13`; crypto_alt avg `-9.445` n `240`; crypto_major avg `-7.9811` n `8`; equity avg `-2.3118` n `169`; fx avg `-0.0684` n `6`; index avg `-0.2136` n `27`; metal avg `-0.2181` n `21`; unknown avg `1.042` n `1137`
- 24h: commodity avg `-0.9567` n `13`; crypto_alt avg `-13.4431` n `240`; crypto_major avg `-12.9432` n `8`; equity avg `-5.3879` n `169`; fx avg `-0.051` n `6`; index avg `-0.6132` n `27`; metal avg `0.1905` n `21`; unknown avg `9.9585` n `1009`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1306`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
