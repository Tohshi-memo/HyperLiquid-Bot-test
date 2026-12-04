# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T20:37:27.777468+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.1672` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.9217` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0357` n `13`; crypto_alt avg `0.4591` n `240`; crypto_major avg `0.6736` n `8`; equity avg `0.0237` n `169`; fx avg `-0.0087` n `6`; index avg `0.0018` n `27`; metal avg `0.0115` n `21`; unknown avg `2.7897` n `1270`
- 1h: commodity avg `-0.0485` n `13`; crypto_alt avg `-0.8634` n `240`; crypto_major avg `-0.8502` n `8`; equity avg `-0.8607` n `169`; fx avg `-0.0121` n `6`; index avg `-0.0711` n `27`; metal avg `-0.0525` n `21`; unknown avg `3.1533` n `1243`
- 4h: commodity avg `-0.1055` n `13`; crypto_alt avg `-1.49` n `240`; crypto_major avg `-2.0124` n `8`; equity avg `-0.7623` n `169`; fx avg `-0.0282` n `6`; index avg `-0.0907` n `27`; metal avg `0.1548` n `21`; unknown avg `4.3627` n `1225`
- 24h: commodity avg `-0.8121` n `13`; crypto_alt avg `-4.3244` n `240`; crypto_major avg `-4.9108` n `8`; equity avg `-3.8347` n `169`; fx avg `0.024` n `6`; index avg `-0.4621` n `27`; metal avg `0.1514` n `21`; unknown avg `12.864` n `1089`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1035`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
