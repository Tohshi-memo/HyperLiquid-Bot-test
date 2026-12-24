# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T02:37:27.965185+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.021` n `13`; crypto_alt avg `-0.1104` n `240`; crypto_major avg `-0.0986` n `8`; equity avg `-0.0804` n `196`; fx avg `-0.0071` n `6`; index avg `-0.0111` n `27`; metal avg `-0.0431` n `21`; unknown avg `-0.0283` n `1365`
- 1h: commodity avg `-0.0627` n `13`; crypto_alt avg `-0.098` n `240`; crypto_major avg `0.05` n `8`; equity avg `-0.1937` n `196`; fx avg `0.0251` n `6`; index avg `-0.025` n `27`; metal avg `0.0843` n `21`; unknown avg `-0.3331` n `1346`
- 4h: commodity avg `-0.1095` n `13`; crypto_alt avg `-0.2973` n `240`; crypto_major avg `-0.0459` n `8`; equity avg `-0.5668` n `196`; fx avg `0.0154` n `6`; index avg `-0.0962` n `27`; metal avg `0.0113` n `21`; unknown avg `-1.0517` n `1332`
- 24h: commodity avg `-0.6866` n `13`; crypto_alt avg `1.5291` n `240`; crypto_major avg `1.2554` n `8`; equity avg `1.8648` n `196`; fx avg `-0.0446` n `6`; index avg `0.1611` n `27`; metal avg `0.2806` n `21`; unknown avg `3.1749` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1349`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0722`, n `668`, weak_sample_signal
