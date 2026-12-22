# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T18:22:33.850636+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.038` n `13`; crypto_alt avg `0.1034` n `240`; crypto_major avg `0.121` n `8`; equity avg `0.1076` n `188`; fx avg `0.0001` n `6`; index avg `0.0138` n `27`; metal avg `0.0352` n `21`; unknown avg `-0.0913` n `1368`
- 1h: commodity avg `0.02` n `13`; crypto_alt avg `-0.0969` n `240`; crypto_major avg `0.1427` n `8`; equity avg `0.1821` n `188`; fx avg `0.0103` n `6`; index avg `0.0248` n `27`; metal avg `-0.0048` n `21`; unknown avg `0.0751` n `1346`
- 4h: commodity avg `-0.0756` n `13`; crypto_alt avg `-0.8607` n `240`; crypto_major avg `-0.5757` n `8`; equity avg `-0.8355` n `188`; fx avg `-0.0213` n `6`; index avg `-0.0253` n `27`; metal avg `0.0511` n `21`; unknown avg `-0.2846` n `1330`
- 24h: commodity avg `0.8443` n `13`; crypto_alt avg `-1.3803` n `240`; crypto_major avg `-0.5461` n `8`; equity avg `-3.0456` n `188`; fx avg `0.0773` n `6`; index avg `-0.222` n `27`; metal avg `-0.3163` n `21`; unknown avg `0.6679` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1292`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1235`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1197`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.066`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
