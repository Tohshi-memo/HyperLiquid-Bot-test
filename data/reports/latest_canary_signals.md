# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T23:31:29.169653+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.0418` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.526` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0046` n `13`; crypto_alt avg `-0.0304` n `240`; crypto_major avg `-0.0039` n `8`; equity avg `-0.0001` n `206`; fx avg `-0.0005` n `6`; index avg `-0.0028` n `27`; metal avg `0.0062` n `21`; unknown avg `0.8099` n `1509`
- 1h: commodity avg `-0.0267` n `13`; crypto_alt avg `-0.0539` n `240`; crypto_major avg `0.2015` n `8`; equity avg `-0.1312` n `206`; fx avg `-0.0197` n `6`; index avg `-0.0203` n `27`; metal avg `-0.0432` n `21`; unknown avg `0.2167` n `1471`
- 4h: commodity avg `0.3351` n `13`; crypto_alt avg `1.6112` n `240`; crypto_major avg `2.0447` n `8`; equity avg `0.5187` n `206`; fx avg `-0.0018` n `6`; index avg `0.0254` n `27`; metal avg `0.0029` n `21`; unknown avg `3.0741` n `1193`
- 24h: commodity avg `-0.4656` n `13`; crypto_alt avg `2.1098` n `240`; crypto_major avg `1.5763` n `8`; equity avg `-0.6839` n `206`; fx avg `-0.0626` n `6`; index avg `-0.1322` n `27`; metal avg `-0.2023` n `21`; unknown avg `2.8107` n `1148`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1856`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1749`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1439`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1349`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1297`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1111`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
