# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T21:37:40.969580+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0206` n `13`; crypto_alt avg `-0.0329` n `240`; crypto_major avg `0.0391` n `8`; equity avg `0.2141` n `168`; fx avg `0.0136` n `6`; index avg `0.0057` n `27`; metal avg `0.0126` n `21`; unknown avg `157.7139` n `1264`
- 1h: commodity avg `0.0308` n `13`; crypto_alt avg `-0.2877` n `240`; crypto_major avg `-0.2447` n `8`; equity avg `-0.3772` n `168`; fx avg `-0.0031` n `6`; index avg `-0.0188` n `27`; metal avg `-0.0671` n `21`; unknown avg `3.6952` n `1234`
- 4h: commodity avg `0.0303` n `13`; crypto_alt avg `-0.3282` n `240`; crypto_major avg `-0.1032` n `8`; equity avg `-0.0045` n `168`; fx avg `0.0337` n `6`; index avg `0.0456` n `27`; metal avg `0.0133` n `21`; unknown avg `3.1254` n `1206`
- 24h: commodity avg `1.2575` n `13`; crypto_alt avg `2.5843` n `240`; crypto_major avg `2.6498` n `8`; equity avg `2.8082` n `168`; fx avg `0.1126` n `6`; index avg `0.2771` n `27`; metal avg `0.0781` n `21`; unknown avg `2.9563` n `1096`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0667`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0559`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0549`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0488`, n `668`, weak_sample_signal
