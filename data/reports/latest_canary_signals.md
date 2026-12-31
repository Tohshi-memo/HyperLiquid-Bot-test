# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T19:07:34.491981+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.1347` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.1` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.9699` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.8253` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0349` n `13`; crypto_alt avg `0.0421` n `240`; crypto_major avg `0.0782` n `8`; equity avg `0.1354` n `212`; fx avg `-0.0006` n `6`; index avg `0.0122` n `27`; metal avg `0.0147` n `21`; unknown avg `0.0273` n `1476`
- 1h: commodity avg `0.0818` n `13`; crypto_alt avg `-0.0924` n `240`; crypto_major avg `-0.0704` n `8`; equity avg `0.1802` n `212`; fx avg `-0.0014` n `6`; index avg `0.0144` n `27`; metal avg `0.0095` n `21`; unknown avg `1.994` n `1476`
- 4h: commodity avg `0.0082` n `13`; crypto_alt avg `-1.7705` n `240`; crypto_major avg `-2.1265` n `8`; equity avg `-1.0104` n `212`; fx avg `-0.0385` n `6`; index avg `-0.1566` n `27`; metal avg `-0.3012` n `21`; unknown avg `6.5104` n `1458`
- 24h: commodity avg `1.1228` n `13`; crypto_alt avg `0.5986` n `240`; crypto_major avg `1.6878` n `8`; equity avg `-1.1977` n `212`; fx avg `-0.1386` n `6`; index avg `-0.1491` n `27`; metal avg `1.3138` n `21`; unknown avg `2.5773` n `1077`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1424`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1359`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1313`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1197`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1111`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
