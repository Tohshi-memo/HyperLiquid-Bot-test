# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T12:07:26.559378+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1077` n `13`; crypto_alt avg `0.0468` n `240`; crypto_major avg `0.151` n `8`; equity avg `0.0045` n `198`; fx avg `-0.0106` n `6`; index avg `0.0011` n `27`; metal avg `0.008` n `21`; unknown avg `-0.1997` n `1336`
- 1h: commodity avg `0.121` n `13`; crypto_alt avg `-0.0002` n `240`; crypto_major avg `0.2807` n `8`; equity avg `0.0385` n `198`; fx avg `-0.0072` n `6`; index avg `0.0114` n `27`; metal avg `0.016` n `21`; unknown avg `-0.5712` n `1338`
- 4h: commodity avg `0.0759` n `13`; crypto_alt avg `0.2333` n `240`; crypto_major avg `0.7106` n `8`; equity avg `0.1082` n `198`; fx avg `-0.0305` n `6`; index avg `0.0166` n `27`; metal avg `0.0215` n `21`; unknown avg `-0.4075` n `1326`
- 24h: commodity avg `-0.2665` n `13`; crypto_alt avg `1.6676` n `240`; crypto_major avg `2.5662` n `8`; equity avg `0.1859` n `198`; fx avg `-0.0063` n `6`; index avg `-0.0144` n `27`; metal avg `0.0592` n `21`; unknown avg `0.5854` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1262`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0716`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0605`, n `668`, weak_sample_signal
