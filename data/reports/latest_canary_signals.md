# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T08:52:43.797602+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0584` n `13`; crypto_alt avg `0.0622` n `240`; crypto_major avg `-0.0442` n `8`; equity avg `-0.0205` n `209`; fx avg `0.0266` n `6`; index avg `-0.0061` n `27`; metal avg `-0.0939` n `21`; unknown avg `0.8371` n `1505`
- 1h: commodity avg `0.1747` n `13`; crypto_alt avg `-0.1881` n `240`; crypto_major avg `-0.4139` n `8`; equity avg `-0.092` n `209`; fx avg `0.0395` n `6`; index avg `-0.0261` n `27`; metal avg `-0.0783` n `21`; unknown avg `0.846` n `1439`
- 4h: commodity avg `0.1648` n `13`; crypto_alt avg `-0.4611` n `240`; crypto_major avg `-0.5731` n `8`; equity avg `-0.6605` n `209`; fx avg `-0.0024` n `6`; index avg `-0.0813` n `27`; metal avg `-0.3791` n `21`; unknown avg `2.0776` n `1408`
- 24h: commodity avg `0.4988` n `13`; crypto_alt avg `2.1999` n `240`; crypto_major avg `2.8666` n `8`; equity avg `-0.8325` n `209`; fx avg `-0.068` n `6`; index avg `-0.1836` n `27`; metal avg `0.7802` n `21`; unknown avg `15.7738` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1675`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1645`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1395`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1354`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1153`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1023`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
