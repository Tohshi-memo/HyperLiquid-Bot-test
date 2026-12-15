# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T15:07:36.745157+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.0312` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1137` n `13`; crypto_alt avg `-0.6894` n `240`; crypto_major avg `-0.8664` n `8`; equity avg `-0.4825` n `169`; fx avg `-0.0024` n `6`; index avg `-0.0386` n `27`; metal avg `-0.1032` n `21`; unknown avg `0.2948` n `1264`
- 1h: commodity avg `-0.0506` n `13`; crypto_alt avg `-0.6314` n `240`; crypto_major avg `-1.0593` n `8`; equity avg `-0.2912` n `169`; fx avg `-0.0152` n `6`; index avg `-0.0281` n `27`; metal avg `0.2245` n `21`; unknown avg `0.5582` n `1264`
- 4h: commodity avg `0.1336` n `13`; crypto_alt avg `-0.147` n `240`; crypto_major avg `-0.2118` n `8`; equity avg `-0.1386` n `169`; fx avg `0.0221` n `6`; index avg `-0.022` n `27`; metal avg `0.0294` n `21`; unknown avg `0.5096` n `1250`
- 24h: commodity avg `-0.3907` n `13`; crypto_alt avg `-3.9273` n `240`; crypto_major avg `-3.8693` n `8`; equity avg `-2.7086` n `169`; fx avg `0.1719` n `6`; index avg `-0.3308` n `27`; metal avg `0.0545` n `21`; unknown avg `45.5095` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1583`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1481`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.136`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0985`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.098`, n `668`, weak_sample_signal
