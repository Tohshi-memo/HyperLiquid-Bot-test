# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T14:52:32.133991+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.0074` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7018` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.1682` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1575` n `13`; crypto_alt avg `0.0243` n `240`; crypto_major avg `-0.116` n `8`; equity avg `0.5648` n `169`; fx avg `-0.0171` n `6`; index avg `0.0618` n `27`; metal avg `-0.0348` n `21`; unknown avg `0.1235` n `1275`
- 1h: commodity avg `-0.4167` n `13`; crypto_alt avg `-0.7212` n `240`; crypto_major avg `-1.1189` n `8`; equity avg `-0.3765` n `169`; fx avg `-0.0316` n `6`; index avg `0.0493` n `27`; metal avg `-0.1619` n `21`; unknown avg `12.1068` n `1257`
- 4h: commodity avg `-0.3192` n `13`; crypto_alt avg `-0.9231` n `240`; crypto_major avg `-1.982` n `8`; equity avg `-0.5028` n `169`; fx avg `-0.0638` n `6`; index avg `0.0254` n `27`; metal avg `-0.2802` n `21`; unknown avg `11.9253` n `1247`
- 24h: commodity avg `-1.6093` n `13`; crypto_alt avg `-2.466` n `240`; crypto_major avg `-4.5368` n `8`; equity avg `-4.0872` n `169`; fx avg `-0.086` n `6`; index avg `-0.5052` n `27`; metal avg `-0.8399` n `21`; unknown avg `9.3933` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1386`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1214`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
