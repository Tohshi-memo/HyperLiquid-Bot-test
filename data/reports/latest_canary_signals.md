# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T00:22:30.147070+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.54` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-4.3057` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-3.5422` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.4809` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.4629` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.0222` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0549` n `13`; crypto_alt avg `-0.5907` n `240`; crypto_major avg `-0.4888` n `8`; equity avg `-0.1751` n `212`; fx avg `-0.0085` n `6`; index avg `-0.0182` n `27`; metal avg `-0.0299` n `21`; unknown avg `-0.1431` n `1505`
- 1h: commodity avg `-0.0077` n `13`; crypto_alt avg `-1.1238` n `240`; crypto_major avg `-1.0698` n `8`; equity avg `-0.3153` n `212`; fx avg `-0.0037` n `6`; index avg `-0.0476` n `27`; metal avg `-0.0755` n `21`; unknown avg `5.1743` n `1457`
- 4h: commodity avg `0.6425` n `13`; crypto_alt avg `-3.5496` n `240`; crypto_major avg `-3.6632` n `8`; equity avg `-1.2003` n `212`; fx avg `-0.0305` n `6`; index avg `-0.1823` n `27`; metal avg `-0.121` n `21`; unknown avg `1.4784` n `1229`
- 24h: commodity avg `0.837` n `13`; crypto_alt avg `-2.5698` n `240`; crypto_major avg `-3.1819` n `8`; equity avg `-1.0435` n `212`; fx avg `-0.011` n `6`; index avg `-0.1659` n `27`; metal avg `-0.1376` n `21`; unknown avg `1.933` n `1129`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1271`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1245`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1234`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.12`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
