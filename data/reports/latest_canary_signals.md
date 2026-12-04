# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T14:22:31.691107+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0018` n `13`; crypto_alt avg `-0.1214` n `240`; crypto_major avg `-0.0604` n `8`; equity avg `-0.37` n `169`; fx avg `0.0022` n `6`; index avg `-0.0337` n `27`; metal avg `-0.0718` n `21`; unknown avg `0.3346` n `1265`
- 1h: commodity avg `-0.025` n `13`; crypto_alt avg `0.0954` n `240`; crypto_major avg `0.3259` n `8`; equity avg `-0.2435` n `169`; fx avg `0.0214` n `6`; index avg `-0.0197` n `27`; metal avg `0.562` n `21`; unknown avg `7.1048` n `1251`
- 4h: commodity avg `-0.2662` n `13`; crypto_alt avg `0.1144` n `240`; crypto_major avg `0.5973` n `8`; equity avg `-0.1672` n `169`; fx avg `0.0164` n `6`; index avg `0.0052` n `27`; metal avg `0.6429` n `21`; unknown avg `1.3061` n `1229`
- 24h: commodity avg `-0.6408` n `13`; crypto_alt avg `-1.7246` n `240`; crypto_major avg `-0.4463` n `8`; equity avg `-0.7696` n `169`; fx avg `0.0004` n `6`; index avg `-0.1722` n `27`; metal avg `-0.2393` n `21`; unknown avg `339.6141` n `1097`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1085`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0704`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
