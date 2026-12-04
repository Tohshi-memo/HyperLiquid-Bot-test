# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T07:07:35.711540+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.4055` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0126` n `13`; crypto_alt avg `-0.272` n `240`; crypto_major avg `-0.1473` n `8`; equity avg `0.0365` n `169`; fx avg `0.0165` n `6`; index avg `0.0089` n `27`; metal avg `-0.0663` n `21`; unknown avg `-0.0718` n `1247`
- 1h: commodity avg `0.0266` n `13`; crypto_alt avg `0.2775` n `240`; crypto_major avg `0.296` n `8`; equity avg `0.0872` n `169`; fx avg `0.0438` n `6`; index avg `0.01` n `27`; metal avg `-0.0879` n `21`; unknown avg `124.2825` n `1249`
- 4h: commodity avg `-0.041` n `13`; crypto_alt avg `-0.7707` n `240`; crypto_major avg `-1.6344` n `8`; equity avg `-1.7764` n `169`; fx avg `0.0584` n `6`; index avg `-0.2289` n `27`; metal avg `-0.5993` n `21`; unknown avg `1.8115` n `1215`
- 24h: commodity avg `-0.3932` n `13`; crypto_alt avg `-1.6206` n `240`; crypto_major avg `-2.7618` n `8`; equity avg `-2.0247` n `169`; fx avg `-0.0548` n `6`; index avg `-0.3258` n `27`; metal avg `-0.9532` n `21`; unknown avg `419.5117` n `1008`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.105`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0643`, n `668`, weak_sample_signal
