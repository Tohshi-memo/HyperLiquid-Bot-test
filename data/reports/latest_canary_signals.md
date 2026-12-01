# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T11:07:24.180922+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1103` n `13`; crypto_alt avg `0.2014` n `239`; crypto_major avg `0.1182` n `8`; equity avg `0.1832` n `168`; fx avg `-0.0179` n `6`; index avg `0.022` n `27`; metal avg `0.0284` n `21`; unknown avg `0.0957` n `1253`
- 1h: commodity avg `-0.063` n `13`; crypto_alt avg `0.2514` n `239`; crypto_major avg `0.3425` n `8`; equity avg `0.6016` n `168`; fx avg `-0.0088` n `6`; index avg `0.0404` n `27`; metal avg `0.0619` n `21`; unknown avg `0.0221` n `1259`
- 4h: commodity avg `-0.1653` n `13`; crypto_alt avg `0.6571` n `239`; crypto_major avg `0.926` n `8`; equity avg `1.6283` n `168`; fx avg `0.0623` n `6`; index avg `0.121` n `27`; metal avg `0.165` n `21`; unknown avg `29.9742` n `1237`
- 24h: commodity avg `-0.2773` n `13`; crypto_alt avg `2.7023` n `239`; crypto_major avg `2.6343` n `8`; equity avg `2.7079` n `168`; fx avg `0.0189` n `6`; index avg `0.2062` n `27`; metal avg `0.0434` n `21`; unknown avg `0.6683` n `1117`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0622`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0519`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0517`, n `668`, weak_sample_signal
