# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T06:07:34.744833+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.53` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0009` n `13`; crypto_alt avg `-0.1577` n `240`; crypto_major avg `-0.1272` n `8`; equity avg `0.0102` n `206`; fx avg `-0.0076` n `6`; index avg `0.0054` n `27`; metal avg `0.0599` n `21`; unknown avg `-0.1108` n `1368`
- 1h: commodity avg `-0.0182` n `13`; crypto_alt avg `-0.3012` n `240`; crypto_major avg `-0.1583` n `8`; equity avg `-0.0315` n `206`; fx avg `0.0104` n `6`; index avg `0.0121` n `27`; metal avg `0.0701` n `21`; unknown avg `1.0105` n `1362`
- 4h: commodity avg `0.0744` n `13`; crypto_alt avg `0.6313` n `240`; crypto_major avg `0.4293` n `8`; equity avg `0.3685` n `206`; fx avg `-0.0582` n `6`; index avg `0.0411` n `27`; metal avg `0.2732` n `21`; unknown avg `2.9149` n `1336`
- 24h: commodity avg `-0.3247` n `13`; crypto_alt avg `0.6299` n `240`; crypto_major avg `0.4732` n `8`; equity avg `1.1956` n `206`; fx avg `-0.0588` n `6`; index avg `0.1459` n `27`; metal avg `0.2212` n `21`; unknown avg `6.1663` n `932`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.138`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1374`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1337`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.103`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
