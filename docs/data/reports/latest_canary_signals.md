# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T10:07:33.627990+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2714` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0248` n `13`; crypto_alt avg `-0.0845` n `240`; crypto_major avg `-0.1144` n `8`; equity avg `0.2383` n `169`; fx avg `-0.0105` n `6`; index avg `0.0218` n `27`; metal avg `-0.0336` n `21`; unknown avg `0.167` n `1247`
- 1h: commodity avg `-0.0866` n `13`; crypto_alt avg `-0.1126` n `240`; crypto_major avg `-0.3312` n `8`; equity avg `0.1412` n `169`; fx avg `-0.0147` n `6`; index avg `0.0019` n `27`; metal avg `-0.0552` n `21`; unknown avg `0.702` n `1253`
- 4h: commodity avg `-0.3179` n `13`; crypto_alt avg `-0.6529` n `240`; crypto_major avg `-1.269` n `8`; equity avg `0.1154` n `169`; fx avg `0.0135` n `6`; index avg `0.0024` n `27`; metal avg `0.0167` n `21`; unknown avg `-0.6084` n `1161`
- 24h: commodity avg `-0.5937` n `13`; crypto_alt avg `-0.1844` n `240`; crypto_major avg `-1.6114` n `8`; equity avg `-1.0423` n `169`; fx avg `-0.0264` n `6`; index avg `-0.2188` n `27`; metal avg `-0.8793` n `21`; unknown avg `165.9095` n `1048`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0652`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0629`, n `668`, weak_sample_signal
