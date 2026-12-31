# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T14:52:29.036147+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.1` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0198` n `13`; crypto_alt avg `-0.6878` n `240`; crypto_major avg `-0.8415` n `8`; equity avg `-0.3903` n `209`; fx avg `0.0067` n `6`; index avg `-0.0203` n `27`; metal avg `-0.1242` n `21`; unknown avg `3.2507` n `1505`
- 1h: commodity avg `0.1853` n `13`; crypto_alt avg `-1.097` n `240`; crypto_major avg `-0.8933` n `8`; equity avg `-0.4344` n `209`; fx avg `-0.005` n `6`; index avg `-0.0208` n `27`; metal avg `0.1984` n `21`; unknown avg `1.6243` n `1477`
- 4h: commodity avg `-0.1781` n `13`; crypto_alt avg `-0.958` n `240`; crypto_major avg `-0.3821` n `8`; equity avg `-0.5402` n `209`; fx avg `-0.0785` n `6`; index avg `-0.0164` n `27`; metal avg `0.5209` n `21`; unknown avg `3.4809` n `1459`
- 24h: commodity avg `0.772` n `13`; crypto_alt avg `0.2061` n `240`; crypto_major avg `2.0491` n `8`; equity avg `-1.7231` n `209`; fx avg `-0.1308` n `6`; index avg `-0.1738` n `27`; metal avg `1.2803` n `21`; unknown avg `16.5412` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1585`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1578`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1362`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1327`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1305`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1043`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
