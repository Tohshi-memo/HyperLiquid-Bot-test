# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T14:22:29.994041+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.6395` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.4858` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0049` n `13`; crypto_alt avg `-0.1457` n `239`; crypto_major avg `-0.1193` n `8`; equity avg `-0.107` n `168`; fx avg `0.0` n `6`; index avg `-0.0105` n `27`; metal avg `-0.0042` n `20`; unknown avg `1.1644` n `1265`
- 1h: commodity avg `-0.0082` n `13`; crypto_alt avg `0.1046` n `239`; crypto_major avg `0.1117` n `8`; equity avg `0.2855` n `168`; fx avg `0.0206` n `6`; index avg `0.0429` n `27`; metal avg `0.0454` n `20`; unknown avg `4.9986` n `1259`
- 4h: commodity avg `-0.035` n `13`; crypto_alt avg `2.2024` n `239`; crypto_major avg `2.6045` n `8`; equity avg `1.2723` n `168`; fx avg `0.015` n `6`; index avg `0.1504` n `27`; metal avg `0.1187` n `20`; unknown avg `229.3422` n `1250`
- 24h: commodity avg `0.006` n `13`; crypto_alt avg `-0.6043` n `239`; crypto_major avg `0.7736` n `8`; equity avg `1.454` n `168`; fx avg `0.0184` n `6`; index avg `0.1896` n `27`; metal avg `0.0232` n `20`; unknown avg `47.5759` n `1075`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1564`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1346`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1284`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
