# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T16:18:58.192406+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0011` n `13`; crypto_alt avg `-0.0194` n `240`; crypto_major avg `-0.0194` n `8`; equity avg `-0.0074` n `169`; fx avg `-0.0006` n `6`; index avg `0.0` n `27`; metal avg `-0.0033` n `21`; unknown avg `154.3079` n `1263`
- 1h: commodity avg `-0.0104` n `13`; crypto_alt avg `-0.1627` n `240`; crypto_major avg `-0.1964` n `8`; equity avg `-0.1494` n `169`; fx avg `-0.0064` n `6`; index avg `-0.0194` n `27`; metal avg `-0.0084` n `21`; unknown avg `-0.3513` n `1243`
- 4h: commodity avg `0.0231` n `13`; crypto_alt avg `0.0186` n `240`; crypto_major avg `0.2929` n `8`; equity avg `0.0001` n `169`; fx avg `-0.0141` n `6`; index avg `-0.0094` n `27`; metal avg `-0.0009` n `21`; unknown avg `0.5364` n `1238`
- 24h: commodity avg `0.0849` n `13`; crypto_alt avg `0.0543` n `240`; crypto_major avg `-0.0364` n `8`; equity avg `0.0169` n `169`; fx avg `0.0074` n `6`; index avg `0.0004` n `27`; metal avg `0.001` n `21`; unknown avg `0.5888` n `1090`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1476`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1455`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1299`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
