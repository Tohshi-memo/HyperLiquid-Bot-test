# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T17:52:33.176238+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0038` n `13`; crypto_alt avg `-0.0523` n `240`; crypto_major avg `-0.2086` n `8`; equity avg `0.0347` n `169`; fx avg `0.0` n `6`; index avg `0.0054` n `27`; metal avg `0.0124` n `21`; unknown avg `-0.1039` n `1271`
- 1h: commodity avg `-0.0079` n `13`; crypto_alt avg `-0.6992` n `240`; crypto_major avg `-0.643` n `8`; equity avg `-0.0131` n `169`; fx avg `0.014` n `6`; index avg `-0.0069` n `27`; metal avg `0.0172` n `21`; unknown avg `-0.0146` n `1225`
- 4h: commodity avg `-0.0409` n `13`; crypto_alt avg `0.2654` n `240`; crypto_major avg `0.9471` n `8`; equity avg `0.9495` n `169`; fx avg `0.0128` n `6`; index avg `0.1264` n `27`; metal avg `0.0918` n `21`; unknown avg `363.2398` n `1215`
- 24h: commodity avg `0.1066` n `13`; crypto_alt avg `4.1823` n `240`; crypto_major avg `4.942` n `8`; equity avg `1.365` n `169`; fx avg `0.0559` n `6`; index avg `0.0844` n `27`; metal avg `0.1497` n `21`; unknown avg `84.3374` n `1071`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1478`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1334`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
