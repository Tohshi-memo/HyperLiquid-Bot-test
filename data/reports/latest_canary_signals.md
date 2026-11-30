# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T15:22:27.099156+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1406` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0499` n `13`; crypto_alt avg `0.0768` n `239`; crypto_major avg `0.1329` n `8`; equity avg `-0.107` n `168`; fx avg `0.0165` n `6`; index avg `0.0027` n `27`; metal avg `0.0087` n `21`; unknown avg `0.0765` n `1265`
- 1h: commodity avg `0.0176` n `13`; crypto_alt avg `0.0471` n `239`; crypto_major avg `0.0148` n `8`; equity avg `1.2911` n `168`; fx avg `-0.0002` n `6`; index avg `0.0658` n `27`; metal avg `0.1034` n `21`; unknown avg `200.5972` n `1261`
- 4h: commodity avg `0.0254` n `13`; crypto_alt avg `-1.0052` n `239`; crypto_major avg `-1.1301` n `8`; equity avg `0.2319` n `168`; fx avg `-0.0862` n `6`; index avg `0.0105` n `27`; metal avg `-0.252` n `21`; unknown avg `40.2488` n `1249`
- 24h: commodity avg `0.1276` n `13`; crypto_alt avg `-0.8042` n `239`; crypto_major avg `-0.9674` n `8`; equity avg `1.6997` n `168`; fx avg `-0.2392` n `6`; index avg `0.2563` n `27`; metal avg `-0.3558` n `20`; unknown avg `10.3597` n `1025`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.1222`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
