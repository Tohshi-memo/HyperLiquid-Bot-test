# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T11:37:48.700562+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0419` n `13`; crypto_alt avg `0.1429` n `240`; crypto_major avg `-0.0621` n `8`; equity avg `-0.0205` n `188`; fx avg `-0.0099` n `6`; index avg `-0.0001` n `27`; metal avg `-0.0409` n `21`; unknown avg `0.2489` n `1376`
- 1h: commodity avg `-0.0898` n `13`; crypto_alt avg `-0.1158` n `240`; crypto_major avg `-0.1429` n `8`; equity avg `-0.1033` n `188`; fx avg `-0.0336` n `6`; index avg `-0.0035` n `27`; metal avg `0.0066` n `21`; unknown avg `0.6374` n `1358`
- 4h: commodity avg `-0.3284` n `13`; crypto_alt avg `0.281` n `240`; crypto_major avg `-0.0545` n `8`; equity avg `-0.0019` n `188`; fx avg `-0.0391` n `6`; index avg `0.0072` n `27`; metal avg `0.1308` n `21`; unknown avg `1.7206` n `1308`
- 24h: commodity avg `-0.5683` n `13`; crypto_alt avg `1.376` n `240`; crypto_major avg `2.0421` n `8`; equity avg `0.0052` n `188`; fx avg `-0.0548` n `6`; index avg `0.0982` n `27`; metal avg `0.2344` n `21`; unknown avg `3.5768` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1772`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0583`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0554`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0544`, n `668`, weak_sample_signal
