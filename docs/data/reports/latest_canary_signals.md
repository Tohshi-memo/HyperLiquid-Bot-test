# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T05:52:32.240805+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.55` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0289` n `13`; crypto_alt avg `-0.1286` n `240`; crypto_major avg `-0.198` n `8`; equity avg `-0.06` n `206`; fx avg `0.0184` n `6`; index avg `-0.0033` n `27`; metal avg `0.058` n `21`; unknown avg `3.6485` n `1398`
- 1h: commodity avg `0.0049` n `13`; crypto_alt avg `-0.2129` n `240`; crypto_major avg `-0.18` n `8`; equity avg `-0.0147` n `206`; fx avg `-0.0067` n `6`; index avg `0.0185` n `27`; metal avg `0.032` n `21`; unknown avg `0.5328` n `1376`
- 4h: commodity avg `0.0566` n `13`; crypto_alt avg `0.434` n `240`; crypto_major avg `0.1682` n `8`; equity avg `0.1234` n `206`; fx avg `-0.0555` n `6`; index avg `0.0264` n `27`; metal avg `0.1702` n `21`; unknown avg `3.0748` n `1354`
- 24h: commodity avg `-0.3316` n `13`; crypto_alt avg `0.872` n `240`; crypto_major avg `0.6895` n `8`; equity avg `1.1483` n `206`; fx avg `-0.0603` n `6`; index avg `0.1478` n `27`; metal avg `0.2271` n `21`; unknown avg `5.2851` n `930`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1401`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1391`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1303`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1037`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
