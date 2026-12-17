# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T06:52:40.197672+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0185` n `13`; crypto_alt avg `0.0009` n `240`; crypto_major avg `0.2172` n `8`; equity avg `0.054` n `170`; fx avg `-0.0008` n `6`; index avg `-0.0005` n `27`; metal avg `0.0096` n `21`; unknown avg `-0.181` n `1280`
- 1h: commodity avg `-0.1131` n `13`; crypto_alt avg `-0.0057` n `240`; crypto_major avg `0.4113` n `8`; equity avg `0.2956` n `170`; fx avg `-0.0337` n `6`; index avg `0.0335` n `27`; metal avg `0.1033` n `21`; unknown avg `-0.0441` n `1244`
- 4h: commodity avg `-0.0694` n `13`; crypto_alt avg `0.8277` n `240`; crypto_major avg `0.8` n `8`; equity avg `0.5016` n `170`; fx avg `-0.042` n `6`; index avg `0.0213` n `27`; metal avg `0.2774` n `21`; unknown avg `0.1771` n `1208`
- 24h: commodity avg `0.8804` n `13`; crypto_alt avg `2.0622` n `240`; crypto_major avg `1.7981` n `8`; equity avg `3.6058` n `170`; fx avg `-0.1955` n `6`; index avg `0.319` n `27`; metal avg `0.3878` n `21`; unknown avg `2.1504` n `1077`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1798`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0724`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0714`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0677`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.059`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0456`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0413`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0311`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0297`, n `668`, weak_sample_signal
