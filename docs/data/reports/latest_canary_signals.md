# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T07:52:25.132948+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.0723` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0533` n `13`; crypto_alt avg `-0.4935` n `240`; crypto_major avg `-0.6289` n `8`; equity avg `-0.1494` n `169`; fx avg `0.0154` n `6`; index avg `-0.015` n `27`; metal avg `0.0689` n `21`; unknown avg `0.6322` n `1248`
- 1h: commodity avg `-0.1125` n `13`; crypto_alt avg `-0.817` n `240`; crypto_major avg `-1.1138` n `8`; equity avg `-0.3674` n `169`; fx avg `0.057` n `6`; index avg `-0.0415` n `27`; metal avg `0.14` n `21`; unknown avg `219.5515` n `1158`
- 4h: commodity avg `-0.4023` n `13`; crypto_alt avg `-0.6588` n `240`; crypto_major avg `-0.8696` n `8`; equity avg `-0.1925` n `169`; fx avg `0.0009` n `6`; index avg `-0.0724` n `27`; metal avg `0.3792` n `21`; unknown avg `225.7577` n `1120`
- 24h: commodity avg `-0.3645` n `13`; crypto_alt avg `-3.912` n `240`; crypto_major avg `-4.294` n `8`; equity avg `-4.2726` n `169`; fx avg `-0.1243` n `6`; index avg `-0.6139` n `27`; metal avg `-0.8731` n `21`; unknown avg `78.8552` n `1052`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1724`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1626`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1365`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1344`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1242`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
