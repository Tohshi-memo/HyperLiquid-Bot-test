# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T21:37:32.297931+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0011` n `13`; crypto_alt avg `-0.1138` n `240`; crypto_major avg `-0.1675` n `8`; equity avg `0.0057` n `169`; fx avg `0.0062` n `6`; index avg `0.0082` n `27`; metal avg `0.0033` n `21`; unknown avg `-0.2659` n `1267`
- 1h: commodity avg `0.0071` n `13`; crypto_alt avg `-0.3591` n `240`; crypto_major avg `-0.097` n `8`; equity avg `0.019` n `169`; fx avg `0.011` n `6`; index avg `-0.0041` n `27`; metal avg `-0.0145` n `21`; unknown avg `-0.4289` n `1239`
- 4h: commodity avg `0.0387` n `13`; crypto_alt avg `-0.0966` n `240`; crypto_major avg `0.2073` n `8`; equity avg `0.074` n `169`; fx avg `0.0269` n `6`; index avg `0.0092` n `27`; metal avg `-0.0141` n `21`; unknown avg `0.825` n `1215`
- 24h: commodity avg `0.0496` n `13`; crypto_alt avg `-0.0218` n `240`; crypto_major avg `0.7294` n `8`; equity avg `0.2132` n `169`; fx avg `0.0207` n `6`; index avg `0.0298` n `27`; metal avg `-0.0005` n `21`; unknown avg `1.2368` n `1082`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1453`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1452`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1276`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
