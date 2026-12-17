# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T08:07:31.763740+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0034` n `13`; crypto_alt avg `-0.1016` n `240`; crypto_major avg `-0.3471` n `8`; equity avg `0.0383` n `170`; fx avg `0.0082` n `6`; index avg `0.0054` n `27`; metal avg `-0.0662` n `21`; unknown avg `0.3325` n `1196`
- 1h: commodity avg `-0.0224` n `13`; crypto_alt avg `-0.1439` n `240`; crypto_major avg `-0.1756` n `8`; equity avg `-0.0011` n `170`; fx avg `0.0147` n `6`; index avg `0.0149` n `27`; metal avg `-0.0952` n `21`; unknown avg `0.2043` n `1196`
- 4h: commodity avg `-0.1513` n `13`; crypto_alt avg `0.3916` n `240`; crypto_major avg `0.2069` n `8`; equity avg `0.3763` n `170`; fx avg `-0.0222` n `6`; index avg `0.0432` n `27`; metal avg `0.0384` n `21`; unknown avg `-0.0805` n `1164`
- 24h: commodity avg `0.9009` n `13`; crypto_alt avg `1.6847` n `240`; crypto_major avg `1.0718` n `8`; equity avg `3.4009` n `170`; fx avg `-0.1334` n `6`; index avg `0.2999` n `27`; metal avg `0.3187` n `21`; unknown avg `1.8992` n `1077`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.178`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0625`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.062`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0565`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0464`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0454`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0401`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0281`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0268`, n `668`, weak_sample_signal
