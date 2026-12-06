# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T09:37:30.437543+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.008` n `13`; crypto_alt avg `0.3781` n `240`; crypto_major avg `0.5241` n `8`; equity avg `0.0402` n `169`; fx avg `0.0011` n `6`; index avg `0.0037` n `27`; metal avg `0.0105` n `21`; unknown avg `0.3437` n `1271`
- 1h: commodity avg `-0.0119` n `13`; crypto_alt avg `0.6086` n `240`; crypto_major avg `0.5404` n `8`; equity avg `0.0461` n `169`; fx avg `0.007` n `6`; index avg `-0.0011` n `27`; metal avg `0.0184` n `21`; unknown avg `159.4704` n `1255`
- 4h: commodity avg `0.0044` n `13`; crypto_alt avg `1.3052` n `240`; crypto_major avg `0.882` n `8`; equity avg `0.1002` n `169`; fx avg `0.0083` n `6`; index avg `-0.0013` n `27`; metal avg `0.0303` n `21`; unknown avg `19.9618` n `1189`
- 24h: commodity avg `0.0488` n `13`; crypto_alt avg `1.4455` n `240`; crypto_major avg `1.2925` n `8`; equity avg `0.1434` n `169`; fx avg `0.0707` n `6`; index avg `-0.078` n `27`; metal avg `0.0264` n `21`; unknown avg `252.6705` n `1037`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1399`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0695`, n `668`, weak_sample_signal
