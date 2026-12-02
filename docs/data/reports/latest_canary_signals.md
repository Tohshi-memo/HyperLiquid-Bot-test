# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T13:07:29.473414+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0665` n `13`; crypto_alt avg `-0.1181` n `240`; crypto_major avg `-0.234` n `8`; equity avg `-0.2041` n `168`; fx avg `-0.0248` n `6`; index avg `-0.0234` n `27`; metal avg `-0.0709` n `21`; unknown avg `0.429` n `1253`
- 1h: commodity avg `-0.1483` n `13`; crypto_alt avg `-0.016` n `240`; crypto_major avg `-0.2826` n `8`; equity avg `0.0854` n `168`; fx avg `-0.0438` n `6`; index avg `0.0044` n `27`; metal avg `-0.0426` n `21`; unknown avg `2.0938` n `1255`
- 4h: commodity avg `0.1159` n `13`; crypto_alt avg `0.1948` n `240`; crypto_major avg `-0.37` n `8`; equity avg `0.2377` n `168`; fx avg `-0.0075` n `6`; index avg `0.022` n `27`; metal avg `0.0711` n `21`; unknown avg `0.2968` n `1197`
- 24h: commodity avg `0.844` n `13`; crypto_alt avg `-0.9511` n `240`; crypto_major avg `-1.9053` n `8`; equity avg `-0.6809` n `168`; fx avg `0.0221` n `6`; index avg `-0.0151` n `27`; metal avg `-0.1602` n `21`; unknown avg `5.3057` n `1098`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0639`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0549`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0536`, n `668`, weak_sample_signal
