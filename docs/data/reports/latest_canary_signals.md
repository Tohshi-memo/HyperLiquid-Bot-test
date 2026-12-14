# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T06:07:29.397309+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0054` n `13`; crypto_alt avg `0.3449` n `240`; crypto_major avg `0.5406` n `8`; equity avg `0.2723` n `169`; fx avg `0.0126` n `6`; index avg `0.0183` n `27`; metal avg `0.0549` n `21`; unknown avg `0.1243` n `1225`
- 1h: commodity avg `0.0395` n `13`; crypto_alt avg `0.1154` n `240`; crypto_major avg `0.4294` n `8`; equity avg `-0.066` n `169`; fx avg `0.0112` n `6`; index avg `-0.0265` n `27`; metal avg `0.0149` n `21`; unknown avg `0.396` n `1221`
- 4h: commodity avg `0.2408` n `13`; crypto_alt avg `1.1849` n `240`; crypto_major avg `1.1202` n `8`; equity avg `0.184` n `169`; fx avg `0.0656` n `6`; index avg `-0.001` n `27`; metal avg `0.0197` n `21`; unknown avg `-0.0537` n `1205`
- 24h: commodity avg `0.3078` n `13`; crypto_alt avg `-0.1001` n `240`; crypto_major avg `-0.5952` n `8`; equity avg `-0.9304` n `169`; fx avg `-0.0133` n `6`; index avg `-0.0497` n `27`; metal avg `-0.3083` n `21`; unknown avg `752.549` n `1020`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1581`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1325`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
