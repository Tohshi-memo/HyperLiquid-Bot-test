# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T12:22:42.731183+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.14` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0308` n `13`; crypto_alt avg `-0.0393` n `240`; crypto_major avg `-0.1976` n `8`; equity avg `-0.108` n `209`; fx avg `-0.001` n `6`; index avg `-0.0121` n `27`; metal avg `-0.0442` n `21`; unknown avg `-0.084` n `1505`
- 1h: commodity avg `-0.0884` n `13`; crypto_alt avg `0.0043` n `240`; crypto_major avg `-0.1933` n `8`; equity avg `-0.2957` n `209`; fx avg `0.0037` n `6`; index avg `-0.0272` n `27`; metal avg `-0.0494` n `21`; unknown avg `0.4265` n `1465`
- 4h: commodity avg `0.2381` n `13`; crypto_alt avg `-0.1674` n `240`; crypto_major avg `-0.0365` n `8`; equity avg `-0.2367` n `209`; fx avg `0.0683` n `6`; index avg `-0.0204` n `27`; metal avg `-0.1594` n `21`; unknown avg `3.7227` n `1443`
- 24h: commodity avg `0.6786` n `13`; crypto_alt avg `1.5406` n `240`; crypto_major avg `2.9889` n `8`; equity avg `-1.8343` n `209`; fx avg `-0.0441` n `6`; index avg `-0.2286` n `27`; metal avg `1.0196` n `21`; unknown avg `16.4054` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.164`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1626`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1382`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1354`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0985`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
