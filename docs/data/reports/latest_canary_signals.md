# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T00:52:50.167322+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0154` n `13`; crypto_alt avg `-0.0281` n `240`; crypto_major avg `-0.0758` n `8`; equity avg `-0.0025` n `206`; fx avg `0.0003` n `6`; index avg `0.0013` n `27`; metal avg `0.0041` n `21`; unknown avg `0.4636` n `1371`
- 1h: commodity avg `-0.0096` n `13`; crypto_alt avg `-0.2189` n `240`; crypto_major avg `-0.05` n `8`; equity avg `0.0324` n `206`; fx avg `-0.035` n `6`; index avg `0.0047` n `27`; metal avg `0.0116` n `21`; unknown avg `0.6541` n `1331`
- 4h: commodity avg `-0.0781` n `13`; crypto_alt avg `-0.3007` n `240`; crypto_major avg `-0.3323` n `8`; equity avg `0.0395` n `206`; fx avg `-0.0202` n `6`; index avg `-0.0003` n `27`; metal avg `0.001` n `21`; unknown avg `0.7109` n `1241`
- 24h: commodity avg `-0.108` n `13`; crypto_alt avg `-1.6184` n `240`; crypto_major avg `-1.4035` n `8`; equity avg `0.3809` n `203`; fx avg `-0.0079` n `6`; index avg `-0.0127` n `27`; metal avg `0.0229` n `21`; unknown avg `101.5277` n `1079`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
