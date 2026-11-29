# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T14:07:26.904305+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.3377` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.1926` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0004` n `13`; crypto_alt avg `0.0989` n `239`; crypto_major avg `0.1597` n `8`; equity avg `0.0245` n `168`; fx avg `-0.0016` n `6`; index avg `0.0021` n `27`; metal avg `0.0387` n `20`; unknown avg `0.459` n `1253`
- 1h: commodity avg `0.008` n `13`; crypto_alt avg `1.0192` n `239`; crypto_major avg `1.2886` n `8`; equity avg `0.5744` n `168`; fx avg `0.0152` n `6`; index avg `0.0641` n `27`; metal avg `0.0796` n `20`; unknown avg `0.5641` n `1259`
- 4h: commodity avg `-0.0393` n `13`; crypto_alt avg `1.9574` n `238`; crypto_major avg `2.2984` n `8`; equity avg `1.2251` n `151`; fx avg `0.0043` n `6`; index avg `0.15` n `27`; metal avg `0.1058` n `20`; unknown avg `2.2656` n `1242`
- 24h: commodity avg `0.008` n `13`; crypto_alt avg `-0.286` n `239`; crypto_major avg `1.1897` n `8`; equity avg `1.6454` n `168`; fx avg `0.0305` n `6`; index avg `0.2039` n `27`; metal avg `0.0449` n `20`; unknown avg `47.5066` n `1075`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1557`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.133`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1284`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1197`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
