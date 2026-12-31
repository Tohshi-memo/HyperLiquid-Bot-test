# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T11:37:26.551342+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.1` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0169` n `13`; crypto_alt avg `0.0823` n `240`; crypto_major avg `0.1633` n `8`; equity avg `-0.0217` n `209`; fx avg `0.013` n `6`; index avg `-0.0084` n `27`; metal avg `0.1037` n `21`; unknown avg `0.6135` n `1507`
- 1h: commodity avg `-0.0097` n `13`; crypto_alt avg `0.1166` n `240`; crypto_major avg `0.7183` n `8`; equity avg `0.038` n `209`; fx avg `-0.0238` n `6`; index avg `-0.0039` n `27`; metal avg `0.1495` n `21`; unknown avg `3.8255` n `1481`
- 4h: commodity avg `0.4097` n `13`; crypto_alt avg `-0.2221` n `240`; crypto_major avg `0.0268` n `8`; equity avg `-0.0036` n `209`; fx avg `0.0674` n `6`; index avg `-0.0115` n `27`; metal avg `-0.0024` n `21`; unknown avg `3.5342` n `1417`
- 24h: commodity avg `0.9642` n `13`; crypto_alt avg `1.5075` n `240`; crypto_major avg `2.981` n `8`; equity avg `-1.3559` n `209`; fx avg `-0.0218` n `6`; index avg `-0.1834` n `27`; metal avg `1.1303` n `21`; unknown avg `16.342` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.164`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1627`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.139`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1358`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
