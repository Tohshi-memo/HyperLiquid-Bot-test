# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T02:37:37.711621+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.2566` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.2315` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `1.6559` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0282` n `13`; crypto_alt avg `0.2689` n `239`; crypto_major avg `0.1385` n `8`; equity avg `0.253` n `168`; fx avg `-0.0101` n `6`; index avg `0.0288` n `27`; metal avg `0.119` n `21`; unknown avg `-0.3985` n `1265`
- 1h: commodity avg `0.1219` n `13`; crypto_alt avg `1.8437` n `239`; crypto_major avg `1.774` n `8`; equity avg `1.1058` n `168`; fx avg `0.0142` n `6`; index avg `0.1184` n `27`; metal avg `0.1181` n `21`; unknown avg `1.8828` n `1253`
- 4h: commodity avg `0.0205` n `13`; crypto_alt avg `2.2145` n `239`; crypto_major avg `2.252` n `8`; equity avg `1.1418` n `168`; fx avg `0.0163` n `6`; index avg `0.1736` n `27`; metal avg `-0.0046` n `21`; unknown avg `2.1142` n `1211`
- 24h: commodity avg `-0.3048` n `13`; crypto_alt avg `2.8533` n `239`; crypto_major avg `1.9886` n `8`; equity avg `3.6707` n `168`; fx avg `-0.1903` n `6`; index avg `0.3781` n `27`; metal avg `-0.4314` n `21`; unknown avg `54.3585` n `1049`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0528`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0515`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0513`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0466`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0416`, n `668`, weak_sample_signal
