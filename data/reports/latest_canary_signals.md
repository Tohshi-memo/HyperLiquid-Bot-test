# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T04:52:25.576655+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.06` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0252` n `13`; crypto_alt avg `0.1514` n `240`; crypto_major avg `0.106` n `8`; equity avg `0.0304` n `169`; fx avg `-0.0044` n `6`; index avg `0.0006` n `27`; metal avg `-0.0044` n `21`; unknown avg `-0.0073` n `1274`
- 1h: commodity avg `-0.0701` n `13`; crypto_alt avg `0.8279` n `240`; crypto_major avg `0.8074` n `8`; equity avg `-0.0524` n `169`; fx avg `-0.0473` n `6`; index avg `-0.0175` n `27`; metal avg `-0.0243` n `21`; unknown avg `19.5308` n `1240`
- 4h: commodity avg `-0.0691` n `13`; crypto_alt avg `1.9575` n `240`; crypto_major avg `0.2151` n `8`; equity avg `0.7919` n `169`; fx avg `0.0105` n `6`; index avg `0.0772` n `27`; metal avg `0.048` n `21`; unknown avg `20.7958` n `1244`
- 24h: commodity avg `-0.785` n `13`; crypto_alt avg `-10.8655` n `240`; crypto_major avg `-11.268` n `8`; equity avg `-1.948` n `169`; fx avg `0.0522` n `6`; index avg `-0.2159` n `27`; metal avg `0.8283` n `21`; unknown avg `-1.1418` n `1015`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
