# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T03:07:26.941130+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.411` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.2803` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0633` n `13`; crypto_alt avg `-0.0985` n `239`; crypto_major avg `-0.0086` n `8`; equity avg `0.2493` n `168`; fx avg `-0.0078` n `6`; index avg `0.0243` n `27`; metal avg `0.0213` n `21`; unknown avg `41.3499` n `1251`
- 1h: commodity avg `0.119` n `13`; crypto_alt avg `0.6713` n `239`; crypto_major avg `1.1107` n `8`; equity avg `0.5398` n `168`; fx avg `-0.0322` n `6`; index avg `0.0541` n `27`; metal avg `0.0424` n `21`; unknown avg `1.8935` n `1249`
- 4h: commodity avg `0.2175` n `13`; crypto_alt avg `1.9314` n `239`; crypto_major avg `2.4978` n `8`; equity avg `1.0054` n `168`; fx avg `-0.0598` n `6`; index avg `0.148` n `27`; metal avg `0.0868` n `21`; unknown avg `693.2782` n `1193`
- 24h: commodity avg `0.0402` n `13`; crypto_alt avg `0.8361` n `239`; crypto_major avg `1.9526` n `8`; equity avg `1.4984` n `168`; fx avg `-0.0542` n `6`; index avg `0.2115` n `27`; metal avg `0.0775` n `20`; unknown avg `185.0586` n `970`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.15`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1438`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
