# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T02:22:31.201147+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0218` n `13`; crypto_alt avg `0.4113` n `240`; crypto_major avg `0.5648` n `8`; equity avg `0.2161` n `170`; fx avg `-0.0304` n `6`; index avg `0.028` n `27`; metal avg `0.0043` n `21`; unknown avg `0.436` n `1287`
- 1h: commodity avg `0.1893` n `13`; crypto_alt avg `0.411` n `240`; crypto_major avg `0.7688` n `8`; equity avg `0.6712` n `170`; fx avg `-0.0633` n `6`; index avg `0.058` n `27`; metal avg `-0.1149` n `21`; unknown avg `-0.0168` n `1265`
- 4h: commodity avg `0.1042` n `13`; crypto_alt avg `-0.5073` n `240`; crypto_major avg `-0.3358` n `8`; equity avg `0.3227` n `170`; fx avg `-0.0426` n `6`; index avg `0.0104` n `27`; metal avg `0.1612` n `21`; unknown avg `0.0103` n `1221`
- 24h: commodity avg `0.1052` n `13`; crypto_alt avg `-1.7431` n `240`; crypto_major avg `-0.6593` n `8`; equity avg `-0.0341` n `170`; fx avg `-0.0886` n `6`; index avg `-0.0035` n `27`; metal avg `0.1594` n `21`; unknown avg `1.0284` n `992`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.07`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
