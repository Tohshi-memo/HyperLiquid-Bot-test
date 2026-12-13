# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T18:37:28.939433+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0006` n `13`; crypto_alt avg `0.1332` n `240`; crypto_major avg `0.0779` n `8`; equity avg `0.0099` n `169`; fx avg `-0.0017` n `6`; index avg `0.0004` n `27`; metal avg `0.0008` n `21`; unknown avg `-0.07` n `1277`
- 1h: commodity avg `-0.0415` n `13`; crypto_alt avg `0.1885` n `240`; crypto_major avg `0.2813` n `8`; equity avg `0.0673` n `169`; fx avg `0.0065` n `6`; index avg `0.0081` n `27`; metal avg `0.0029` n `21`; unknown avg `0.6316` n `1265`
- 4h: commodity avg `-0.0515` n `13`; crypto_alt avg `-0.0196` n `240`; crypto_major avg `0.2167` n `8`; equity avg `-0.0542` n `169`; fx avg `0.0048` n `6`; index avg `0.0003` n `27`; metal avg `0.0064` n `21`; unknown avg `3.0357` n `1217`
- 24h: commodity avg `-0.0282` n `13`; crypto_alt avg `0.5187` n `240`; crypto_major avg `1.2394` n `8`; equity avg `0.1749` n `169`; fx avg `0.0104` n `6`; index avg `0.0245` n `27`; metal avg `0.025` n `21`; unknown avg `4.5666` n `1060`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1473`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1462`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1318`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
