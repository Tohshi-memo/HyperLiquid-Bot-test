# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T19:22:31.756340+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0087` n `13`; crypto_alt avg `-0.1898` n `240`; crypto_major avg `-0.1727` n `8`; equity avg `-0.0676` n `206`; fx avg `-0.0055` n `6`; index avg `-0.0011` n `27`; metal avg `-0.0198` n `21`; unknown avg `2.0863` n `1478`
- 1h: commodity avg `-0.1505` n `13`; crypto_alt avg `-0.0306` n `240`; crypto_major avg `-0.1049` n `8`; equity avg `-0.2715` n `206`; fx avg `-0.0108` n `6`; index avg `-0.0192` n `27`; metal avg `-0.1038` n `21`; unknown avg `13.6464` n `1354`
- 4h: commodity avg `-0.4451` n `13`; crypto_alt avg `-0.7203` n `240`; crypto_major avg `-0.9751` n `8`; equity avg `-0.9564` n `206`; fx avg `-0.1332` n `6`; index avg `-0.0575` n `27`; metal avg `-0.2932` n `21`; unknown avg `22.2232` n `1336`
- 24h: commodity avg `-0.3216` n `13`; crypto_alt avg `0.2137` n `240`; crypto_major avg `-1.9` n `8`; equity avg `-0.8243` n `206`; fx avg `-0.187` n `6`; index avg `-0.0878` n `27`; metal avg `-0.2908` n `21`; unknown avg `1.492` n `1118`

## Correlations

- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1363`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1353`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1283`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1177`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1025`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0894`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
