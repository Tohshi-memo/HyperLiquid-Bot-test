# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T19:52:30.733122+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0017` n `13`; crypto_alt avg `0.1753` n `240`; crypto_major avg `0.0141` n `8`; equity avg `0.021` n `196`; fx avg `-0.0058` n `6`; index avg `0.0025` n `27`; metal avg `0.0145` n `21`; unknown avg `0.2113` n `1366`
- 1h: commodity avg `0.1174` n `13`; crypto_alt avg `-0.0108` n `240`; crypto_major avg `0.0245` n `8`; equity avg `0.2052` n `196`; fx avg `0.0073` n `6`; index avg `0.0226` n `27`; metal avg `0.03` n `21`; unknown avg `0.5264` n `1342`
- 4h: commodity avg `0.0657` n `13`; crypto_alt avg `0.9354` n `240`; crypto_major avg `1.3321` n `8`; equity avg `1.1134` n `196`; fx avg `-0.0046` n `6`; index avg `0.0927` n `27`; metal avg `0.3034` n `21`; unknown avg `2.2729` n `1328`
- 24h: commodity avg `-0.8119` n `13`; crypto_alt avg `3.0099` n `240`; crypto_major avg `3.1388` n `8`; equity avg `1.4817` n `194`; fx avg `-0.0845` n `6`; index avg `0.154` n `27`; metal avg `0.2837` n `21`; unknown avg `4.8297` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1577`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1062`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
