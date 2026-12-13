# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T07:07:27.095267+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0027` n `13`; crypto_alt avg `-0.0806` n `240`; crypto_major avg `-0.04` n `8`; equity avg `-0.0424` n `169`; fx avg `0.0` n `6`; index avg `-0.0054` n `27`; metal avg `-0.0021` n `21`; unknown avg `0.3834` n `1262`
- 1h: commodity avg `0.0024` n `13`; crypto_alt avg `0.1028` n `240`; crypto_major avg `0.0448` n `8`; equity avg `0.0105` n `169`; fx avg `-0.0032` n `6`; index avg `0.0098` n `27`; metal avg `-0.0177` n `21`; unknown avg `0.1725` n `1256`
- 4h: commodity avg `0.032` n `13`; crypto_alt avg `0.5229` n `240`; crypto_major avg `0.8877` n `8`; equity avg `0.3242` n `169`; fx avg `-0.0112` n `6`; index avg `0.0333` n `27`; metal avg `-0.0011` n `21`; unknown avg `1.5308` n `1210`
- 24h: commodity avg `0.173` n `13`; crypto_alt avg `1.0079` n `240`; crypto_major avg `1.4141` n `8`; equity avg `0.5151` n `169`; fx avg `0.012` n `6`; index avg `0.0365` n `27`; metal avg `0.0145` n `21`; unknown avg `112.5726` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.154`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1423`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
