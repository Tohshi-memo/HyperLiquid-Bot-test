# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T01:07:29.538397+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0092` n `13`; crypto_alt avg `0.0979` n `240`; crypto_major avg `-0.0382` n `8`; equity avg `0.396` n `169`; fx avg `-0.0007` n `6`; index avg `0.0462` n `27`; metal avg `0.0405` n `21`; unknown avg `0.0026` n `1263`
- 1h: commodity avg `0.0692` n `13`; crypto_alt avg `0.2936` n `240`; crypto_major avg `0.1362` n `8`; equity avg `0.4634` n `169`; fx avg `-0.0827` n `6`; index avg `0.0748` n `27`; metal avg `-0.0029` n `21`; unknown avg `1.5201` n `1255`
- 4h: commodity avg `0.1166` n `13`; crypto_alt avg `-0.1929` n `240`; crypto_major avg `-0.3767` n `8`; equity avg `0.2969` n `169`; fx avg `-0.0634` n `6`; index avg `0.0777` n `27`; metal avg `0.0758` n `21`; unknown avg `-0.2423` n `1199`
- 24h: commodity avg `0.1705` n `13`; crypto_alt avg `-0.3649` n `240`; crypto_major avg `0.6444` n `8`; equity avg `0.5735` n `169`; fx avg `-0.0534` n `6`; index avg `0.1129` n `27`; metal avg `0.1051` n `21`; unknown avg `-0.1962` n `1044`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1491`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1456`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1345`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1109`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0977`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
