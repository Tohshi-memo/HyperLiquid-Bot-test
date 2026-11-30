# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T03:22:33.451045+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.6381` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.4187` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0127` n `13`; crypto_alt avg `0.2654` n `239`; crypto_major avg `0.3453` n `8`; equity avg `0.3376` n `168`; fx avg `-0.0089` n `6`; index avg `0.0376` n `27`; metal avg `0.0542` n `21`; unknown avg `-0.0711` n `1263`
- 1h: commodity avg `0.0916` n `13`; crypto_alt avg `0.9216` n `239`; crypto_major avg `1.044` n `8`; equity avg `0.8131` n `168`; fx avg `-0.0388` n `6`; index avg `0.0748` n `27`; metal avg `0.0845` n `21`; unknown avg `19.8398` n `1253`
- 4h: commodity avg `0.1789` n `13`; crypto_alt avg `1.8789` n `239`; crypto_major avg `2.5976` n `8`; equity avg `1.2111` n `168`; fx avg `-0.0708` n `6`; index avg `0.1608` n `27`; metal avg `-0.0405` n `21`; unknown avg `869.8506` n `1207`
- 24h: commodity avg `0.0554` n `13`; crypto_alt avg `1.0384` n `239`; crypto_major avg `2.3741` n `8`; equity avg `1.8316` n `168`; fx avg `-0.0641` n `6`; index avg `0.246` n `27`; metal avg `0.1354` n `20`; unknown avg `184.4836` n `970`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1478`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1398`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
