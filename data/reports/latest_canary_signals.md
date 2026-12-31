# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T13:07:30.553382+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.01` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.022` n `13`; crypto_alt avg `0.0302` n `240`; crypto_major avg `-0.1572` n `8`; equity avg `-0.0489` n `209`; fx avg `-0.0115` n `6`; index avg `-0.0028` n `27`; metal avg `-0.0275` n `21`; unknown avg `0.0275` n `1481`
- 1h: commodity avg `-0.0329` n `13`; crypto_alt avg `0.3968` n `240`; crypto_major avg `0.313` n `8`; equity avg `-0.1787` n `209`; fx avg `-0.0256` n `6`; index avg `-0.0226` n `27`; metal avg `-0.0309` n `21`; unknown avg `-0.1247` n `1483`
- 4h: commodity avg `0.0035` n `13`; crypto_alt avg `0.2297` n `240`; crypto_major avg `0.6041` n `8`; equity avg `-0.2232` n `209`; fx avg `-0.0181` n `6`; index avg `-0.0158` n `27`; metal avg `-0.2062` n `21`; unknown avg `3.4255` n `1465`
- 24h: commodity avg `0.6743` n `13`; crypto_alt avg `1.9562` n `240`; crypto_major avg `3.4884` n `8`; equity avg `-1.8954` n `209`; fx avg `-0.0533` n `6`; index avg `-0.2496` n `27`; metal avg `1.0307` n `21`; unknown avg `17.1678` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1641`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1625`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1381`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.134`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
