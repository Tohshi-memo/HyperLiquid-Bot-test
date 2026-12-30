# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T23:22:44.941801+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.982` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5508` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.026` n `13`; crypto_alt avg `0.0619` n `240`; crypto_major avg `0.0183` n `8`; equity avg `-0.072` n `206`; fx avg `-0.0079` n `6`; index avg `-0.0126` n `27`; metal avg `-0.0196` n `21`; unknown avg `-0.1259` n `1501`
- 1h: commodity avg `-0.016` n `13`; crypto_alt avg `-0.3062` n `240`; crypto_major avg `-0.1077` n `8`; equity avg `-0.2001` n `206`; fx avg `-0.0193` n `6`; index avg `-0.023` n `27`; metal avg `-0.0672` n `21`; unknown avg `-0.3457` n `1473`
- 4h: commodity avg `0.3891` n `13`; crypto_alt avg `1.5176` n `240`; crypto_major avg `1.9278` n `8`; equity avg `0.377` n `206`; fx avg `-0.0144` n `6`; index avg `0.013` n `27`; metal avg `-0.0542` n `21`; unknown avg `2.4233` n `1191`
- 24h: commodity avg `-0.5076` n `13`; crypto_alt avg `2.1596` n `240`; crypto_major avg `1.5652` n `8`; equity avg `-0.7111` n `206`; fx avg `-0.0642` n `6`; index avg `-0.1262` n `27`; metal avg `-0.2329` n `21`; unknown avg `2.1919` n `1148`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1856`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1749`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1441`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1367`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.135`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.13`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
