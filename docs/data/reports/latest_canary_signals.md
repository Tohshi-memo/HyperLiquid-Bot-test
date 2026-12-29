# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T05:07:36.948061+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.59` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0222` n `13`; crypto_alt avg `-0.0693` n `240`; crypto_major avg `-0.149` n `8`; equity avg `0.0269` n `206`; fx avg `-0.0246` n `6`; index avg `0.0118` n `27`; metal avg `0.0217` n `21`; unknown avg `0.2189` n `1382`
- 1h: commodity avg `0.0802` n `13`; crypto_alt avg `-0.0266` n `240`; crypto_major avg `-0.1074` n `8`; equity avg `0.0301` n `206`; fx avg `-0.0482` n `6`; index avg `0.0005` n `27`; metal avg `-0.0259` n `21`; unknown avg `3.9906` n `1378`
- 4h: commodity avg `0.1869` n `13`; crypto_alt avg `0.659` n `240`; crypto_major avg `0.2531` n `8`; equity avg `0.3664` n `206`; fx avg `-0.0891` n `6`; index avg `0.0304` n `27`; metal avg `0.0759` n `21`; unknown avg `8.3412` n `1356`
- 24h: commodity avg `-0.3182` n `13`; crypto_alt avg `0.914` n `240`; crypto_major avg `0.6851` n `8`; equity avg `0.8423` n `206`; fx avg `-0.0612` n `6`; index avg `0.1201` n `27`; metal avg `0.1403` n `21`; unknown avg `515.6926` n `936`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1235`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1028`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1025`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
