# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T19:37:30.070020+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.008` n `13`; crypto_alt avg `0.0803` n `240`; crypto_major avg `0.1732` n `8`; equity avg `0.0152` n `169`; fx avg `0.0025` n `6`; index avg `-0.0009` n `27`; metal avg `0.0072` n `21`; unknown avg `0.4762` n `1265`
- 1h: commodity avg `0.0233` n `13`; crypto_alt avg `-0.1128` n `240`; crypto_major avg `-0.0912` n `8`; equity avg `-0.0169` n `169`; fx avg `0.0054` n `6`; index avg `0.001` n `27`; metal avg `0.0171` n `21`; unknown avg `0.5515` n `1249`
- 4h: commodity avg `-0.0513` n `13`; crypto_alt avg `-0.0504` n `240`; crypto_major avg `0.1089` n `8`; equity avg `0.0082` n `169`; fx avg `0.0048` n `6`; index avg `0.0127` n `27`; metal avg `0.0181` n `21`; unknown avg `0.8881` n `1195`
- 24h: commodity avg `-0.0153` n `13`; crypto_alt avg `0.3773` n `240`; crypto_major avg `0.9818` n `8`; equity avg `0.2078` n `169`; fx avg `0.0099` n `6`; index avg `0.0282` n `27`; metal avg `0.0368` n `21`; unknown avg `0.7698` n `1044`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1462`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1453`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1296`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
