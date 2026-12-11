# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T09:07:39.222917+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0561` n `13`; crypto_alt avg `-0.1417` n `240`; crypto_major avg `-0.172` n `8`; equity avg `-0.1325` n `169`; fx avg `0.0237` n `6`; index avg `-0.0148` n `27`; metal avg `-0.0177` n `21`; unknown avg `0.6922` n `1250`
- 1h: commodity avg `0.0361` n `13`; crypto_alt avg `0.2033` n `240`; crypto_major avg `0.0539` n `8`; equity avg `-0.0444` n `169`; fx avg `0.0431` n `6`; index avg `0.0172` n `27`; metal avg `0.0407` n `21`; unknown avg `12.8682` n `1170`
- 4h: commodity avg `-0.3046` n `13`; crypto_alt avg `-0.721` n `240`; crypto_major avg `-0.9421` n `8`; equity avg `-0.2577` n `169`; fx avg `0.033` n `6`; index avg `-0.041` n `27`; metal avg `0.3921` n `21`; unknown avg `588.7789` n `1044`
- 24h: commodity avg `-0.3335` n `13`; crypto_alt avg `-2.7652` n `240`; crypto_major avg `-2.5953` n `8`; equity avg `-3.857` n `169`; fx avg `-0.065` n `6`; index avg `-0.5639` n `27`; metal avg `-0.6358` n `21`; unknown avg `8.3278` n `1002`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1644`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1631`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1389`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1222`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1201`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
