# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T06:52:35.977363+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0118` n `13`; crypto_alt avg `0.0398` n `239`; crypto_major avg `0.1184` n `8`; equity avg `0.073` n `168`; fx avg `0.0161` n `6`; index avg `0.0003` n `27`; metal avg `0.0303` n `21`; unknown avg `1.1279` n `1265`
- 1h: commodity avg `0.1341` n `13`; crypto_alt avg `-0.2139` n `239`; crypto_major avg `-0.333` n `8`; equity avg `-0.5238` n `168`; fx avg `0.0525` n `6`; index avg `-0.0585` n `27`; metal avg `0.0905` n `21`; unknown avg `1.9698` n `1241`
- 4h: commodity avg `0.3235` n `13`; crypto_alt avg `-0.6359` n `239`; crypto_major avg `-0.4249` n `8`; equity avg `-1.4535` n `168`; fx avg `0.0452` n `6`; index avg `-0.1369` n `27`; metal avg `0.1795` n `21`; unknown avg `0.9092` n `1223`
- 24h: commodity avg `-0.1962` n `13`; crypto_alt avg `1.9812` n `239`; crypto_major avg `1.3059` n `8`; equity avg `0.7366` n `168`; fx avg `-0.0938` n `6`; index avg `0.0618` n `27`; metal avg `-0.2955` n `21`; unknown avg `53.4884` n `1039`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0526`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0516`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0504`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0469`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `-0.0421`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0386`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.038`, n `668`, weak_sample_signal
