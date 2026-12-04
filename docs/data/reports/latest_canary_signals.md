# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T11:07:33.729615+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0527` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0255` n `13`; crypto_alt avg `-0.2823` n `240`; crypto_major avg `-0.2691` n `8`; equity avg `-0.0136` n `169`; fx avg `-0.0022` n `6`; index avg `0.0072` n `27`; metal avg `0.0326` n `21`; unknown avg `-0.0729` n `1247`
- 1h: commodity avg `0.002` n `13`; crypto_alt avg `0.2857` n `240`; crypto_major avg `0.5465` n `8`; equity avg `0.2892` n `169`; fx avg `-0.0031` n `6`; index avg `0.0407` n `27`; metal avg `0.0802` n `21`; unknown avg `0.2784` n `1249`
- 4h: commodity avg `-0.3419` n `13`; crypto_alt avg `-0.6452` n `240`; crypto_major avg `-1.0196` n `8`; equity avg `0.3182` n `169`; fx avg `-0.0334` n `6`; index avg `0.0331` n `27`; metal avg `0.1852` n `21`; unknown avg `-0.4099` n `1159`
- 24h: commodity avg `-0.5884` n `13`; crypto_alt avg `0.4108` n `240`; crypto_major avg `-0.0494` n `8`; equity avg `-0.672` n `169`; fx avg `-0.0486` n `6`; index avg `-0.1378` n `27`; metal avg `-0.8684` n `21`; unknown avg `160.5576` n `1088`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0673`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0668`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0574`, n `668`, weak_sample_signal
