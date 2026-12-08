# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T14:37:29.962915+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0461` n `13`; crypto_alt avg `-0.108` n `240`; crypto_major avg `-0.0632` n `8`; equity avg `-0.2454` n `169`; fx avg `0.0095` n `6`; index avg `0.0123` n `27`; metal avg `0.1367` n `21`; unknown avg `0.6824` n `1274`
- 1h: commodity avg `-0.3173` n `13`; crypto_alt avg `0.1508` n `240`; crypto_major avg `0.0842` n `8`; equity avg `-0.2944` n `169`; fx avg `0.0552` n `6`; index avg `-0.0005` n `27`; metal avg `0.1059` n `21`; unknown avg `2.8011` n `1260`
- 4h: commodity avg `-0.1853` n `13`; crypto_alt avg `-0.1918` n `240`; crypto_major avg `-0.1137` n `8`; equity avg `-0.6639` n `169`; fx avg `0.0086` n `6`; index avg `-0.0107` n `27`; metal avg `-0.0386` n `21`; unknown avg `0.1569` n `1244`
- 24h: commodity avg `-0.4806` n `13`; crypto_alt avg `2.7715` n `240`; crypto_major avg `0.8362` n `8`; equity avg `5.929` n `169`; fx avg `0.1335` n `6`; index avg `0.1944` n `27`; metal avg `0.0301` n `21`; unknown avg `284.9337` n `1136`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1256`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
