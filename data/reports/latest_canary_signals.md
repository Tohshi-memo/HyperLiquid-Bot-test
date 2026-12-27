# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T04:52:39.021109+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0001` n `13`; crypto_alt avg `0.0004` n `240`; crypto_major avg `0.0157` n `8`; equity avg `-0.0058` n `206`; fx avg `-0.0013` n `6`; index avg `0.0003` n `27`; metal avg `0.0025` n `21`; unknown avg `0.2685` n `1371`
- 1h: commodity avg `-0.0001` n `13`; crypto_alt avg `-0.1007` n `240`; crypto_major avg `-0.1114` n `8`; equity avg `0.0111` n `206`; fx avg `-0.0018` n `6`; index avg `0.0027` n `27`; metal avg `0.0059` n `21`; unknown avg `122.8936` n `1323`
- 4h: commodity avg `-0.0243` n `13`; crypto_alt avg `-0.1244` n `240`; crypto_major avg `-0.1678` n `8`; equity avg `0.0449` n `206`; fx avg `-0.0305` n `6`; index avg `-0.0017` n `27`; metal avg `0.0189` n `21`; unknown avg `134.0621` n `1215`
- 24h: commodity avg `-0.0803` n `13`; crypto_alt avg `-0.6904` n `240`; crypto_major avg `0.3532` n `8`; equity avg `0.6173` n `203`; fx avg `-0.0528` n `6`; index avg `0.0019` n `27`; metal avg `0.0483` n `21`; unknown avg `158.0835` n `1021`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
