# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T13:37:24.837139+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.1305` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.0692` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_metal_divergence: score `1.5006` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0164` n `13`; crypto_alt avg `0.2396` n `239`; crypto_major avg `0.1396` n `8`; equity avg `0.2842` n `168`; fx avg `0.0188` n `6`; index avg `0.042` n `27`; metal avg `0.0067` n `20`; unknown avg `2.4867` n `1265`
- 1h: commodity avg `-0.0138` n `13`; crypto_alt avg `1.4144` n `239`; crypto_major avg `1.5468` n `8`; equity avg `0.6197` n `168`; fx avg `0.0156` n `6`; index avg `0.0687` n `27`; metal avg `0.0462` n `20`; unknown avg `4.2936` n `1262`
- 4h: commodity avg `-0.0266` n `13`; crypto_alt avg `1.716` n `239`; crypto_major avg `2.1039` n `8`; equity avg `1.0256` n `168`; fx avg `0.0071` n `6`; index avg `0.13` n `27`; metal avg `0.0347` n `20`; unknown avg `224.8541` n `1162`
- 24h: commodity avg `0.0363` n `13`; crypto_alt avg `-0.4153` n `239`; crypto_major avg `0.9577` n `8`; equity avg `1.4211` n `168`; fx avg `0.0266` n `6`; index avg `0.1824` n `27`; metal avg `0.0102` n `20`; unknown avg `47.7107` n `1075`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1524`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1272`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1253`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0714`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
