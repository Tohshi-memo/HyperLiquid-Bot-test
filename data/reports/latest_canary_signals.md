# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T23:07:39.959334+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.8569` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.6058` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0167` n `13`; crypto_alt avg `0.0157` n `240`; crypto_major avg `0.192` n `8`; equity avg `-0.0591` n `206`; fx avg `-0.0114` n `6`; index avg `-0.0059` n `27`; metal avg `-0.0267` n `21`; unknown avg `0.0115` n `1479`
- 1h: commodity avg `-0.0037` n `13`; crypto_alt avg `0.5004` n `240`; crypto_major avg `0.7761` n `8`; equity avg `0.0198` n `206`; fx avg `-0.0056` n `6`; index avg `-0.0034` n `27`; metal avg `-0.027` n `21`; unknown avg `6.5497` n `1481`
- 4h: commodity avg `0.2726` n `13`; crypto_alt avg `1.4453` n `240`; crypto_major avg `1.8013` n `8`; equity avg `0.1955` n `206`; fx avg `-0.0029` n `6`; index avg `0.0006` n `27`; metal avg `-0.0556` n `21`; unknown avg `6.2411` n `1201`
- 24h: commodity avg `-0.484` n `13`; crypto_alt avg `1.9372` n `240`; crypto_major avg `1.4399` n `8`; equity avg `-0.6151` n `206`; fx avg `-0.0561` n `6`; index avg `-0.1165` n `27`; metal avg `-0.2237` n `21`; unknown avg `1.7878` n `1156`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1848`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1748`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1435`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1357`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1291`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1111`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1101`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1032`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
