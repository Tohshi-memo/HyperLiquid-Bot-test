# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T11:09:57.814845+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1069` n `13`; crypto_alt avg `0.3134` n `239`; crypto_major avg `0.3136` n `8`; equity avg `0.257` n `168`; fx avg `-0.0164` n `6`; index avg `0.0352` n `27`; metal avg `0.0691` n `21`; unknown avg `0.0427` n `1253`
- 1h: commodity avg `-0.0596` n `13`; crypto_alt avg `0.3638` n `239`; crypto_major avg `0.5384` n `8`; equity avg `0.6755` n `168`; fx avg `-0.0073` n `6`; index avg `0.0536` n `27`; metal avg `0.1026` n `21`; unknown avg `-0.0233` n `1259`
- 4h: commodity avg `-0.1619` n `13`; crypto_alt avg `0.7694` n `239`; crypto_major avg `1.1237` n `8`; equity avg `1.7035` n `168`; fx avg `0.0637` n `6`; index avg `0.1343` n `27`; metal avg `0.2058` n `21`; unknown avg `29.967` n `1237`
- 24h: commodity avg `-0.2739` n `13`; crypto_alt avg `2.8186` n `239`; crypto_major avg `2.8377` n `8`; equity avg `2.7844` n `168`; fx avg `0.0204` n `6`; index avg `0.2196` n `27`; metal avg `0.084` n `21`; unknown avg `0.666` n `1117`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0624`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0582`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0521`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0518`, n `668`, weak_sample_signal
