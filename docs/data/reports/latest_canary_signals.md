# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T02:22:32.451291+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.1451` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.0795` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.6284` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0078` n `13`; crypto_alt avg `-0.0733` n `240`; crypto_major avg `-0.0914` n `8`; equity avg `-0.1276` n `170`; fx avg `-0.0029` n `6`; index avg `-0.0079` n `27`; metal avg `-0.0016` n `21`; unknown avg `-0.0607` n `1280`
- 1h: commodity avg `-0.0067` n `13`; crypto_alt avg `0.8508` n `240`; crypto_major avg `1.144` n `8`; equity avg `0.1259` n `170`; fx avg `0.0032` n `6`; index avg `0.0176` n `27`; metal avg `0.025` n `21`; unknown avg `10.0978` n `1263`
- 4h: commodity avg `-0.0317` n `13`; crypto_alt avg `1.348` n `240`; crypto_major avg `2.1134` n `8`; equity avg `0.485` n `170`; fx avg `0.0151` n `6`; index avg `0.031` n `27`; metal avg `0.0339` n `21`; unknown avg `1.4391` n `1227`
- 24h: commodity avg `-0.0569` n `13`; crypto_alt avg `3.5121` n `240`; crypto_major avg `5.7` n `8`; equity avg `3.6111` n `170`; fx avg `0.0224` n `6`; index avg `0.3163` n `27`; metal avg `-0.0518` n `21`; unknown avg `212.7658` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0675`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
