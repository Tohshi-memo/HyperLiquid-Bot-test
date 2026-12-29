# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T23:07:35.926684+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0068` n `13`; crypto_alt avg `0.1513` n `240`; crypto_major avg `0.11` n `8`; equity avg `0.0872` n `206`; fx avg `-0.016` n `6`; index avg `0.008` n `27`; metal avg `-0.0251` n `21`; unknown avg `-0.0335` n `1478`
- 1h: commodity avg `0.0005` n `13`; crypto_alt avg `0.2036` n `240`; crypto_major avg `0.0862` n `8`; equity avg `0.0035` n `206`; fx avg `-0.0222` n `6`; index avg `0.0051` n `27`; metal avg `-0.0231` n `21`; unknown avg `0.3975` n `1470`
- 4h: commodity avg `0.0218` n `13`; crypto_alt avg `0.5772` n `240`; crypto_major avg `0.6374` n `8`; equity avg `-0.1461` n `206`; fx avg `-0.0217` n `6`; index avg `0.0026` n `27`; metal avg `0.0347` n `21`; unknown avg `1.0152` n `1252`
- 24h: commodity avg `-0.2973` n `13`; crypto_alt avg `0.4976` n `240`; crypto_major avg `-1.5261` n `8`; equity avg `-1.1642` n `206`; fx avg `-0.2058` n `6`; index avg `-0.0908` n `27`; metal avg `-0.2302` n `21`; unknown avg `0.7648` n `1112`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.16`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1422`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1362`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1202`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
