# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T09:52:26.814626+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0333` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0243` n `13`; crypto_alt avg `-0.1279` n `240`; crypto_major avg `0.1129` n `8`; equity avg `0.187` n `169`; fx avg `-0.002` n `6`; index avg `0.0174` n `27`; metal avg `0.0279` n `21`; unknown avg `0.0738` n `1272`
- 1h: commodity avg `0.1338` n `13`; crypto_alt avg `-0.4189` n `240`; crypto_major avg `0.1278` n `8`; equity avg `0.3345` n `169`; fx avg `0.032` n `6`; index avg `0.0429` n `27`; metal avg `0.0113` n `21`; unknown avg `282.8768` n `1256`
- 4h: commodity avg `-0.1388` n `13`; crypto_alt avg `-0.7434` n `240`; crypto_major avg `-1.0613` n `8`; equity avg `-0.2467` n `169`; fx avg `-0.0156` n `6`; index avg `-0.028` n `27`; metal avg `-0.198` n `21`; unknown avg `216.3403` n `1124`
- 24h: commodity avg `-0.1658` n `13`; crypto_alt avg `0.9978` n `240`; crypto_major avg `0.388` n `8`; equity avg `2.0962` n `169`; fx avg `0.0009` n `6`; index avg `0.1004` n `27`; metal avg `-0.1738` n `21`; unknown avg `10.988` n `1066`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1544`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.065`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.06`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0565`, n `668`, weak_sample_signal
