# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T16:37:58.812215+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.7136` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.636` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0086` n `13`; crypto_alt avg `-0.0078` n `240`; crypto_major avg `0.0445` n `8`; equity avg `-0.0073` n `198`; fx avg `-0.001` n `6`; index avg `-0.0007` n `27`; metal avg `0.0119` n `21`; unknown avg `-0.2231` n `1372`
- 1h: commodity avg `0.0` n `5`; crypto_alt avg `0.0897` n `240`; crypto_major avg `0.1768` n `8`; equity avg `0.0906` n `70`; fx avg `0.0` n `1`; index avg `0.0` n `20`; metal avg `0.0044` n `15`; unknown avg `3.41` n `1335`
- 4h: commodity avg `0.0464` n `13`; crypto_alt avg `-1.5178` n `240`; crypto_major avg `-1.6788` n `8`; equity avg `-0.3112` n `198`; fx avg `0.0008` n `6`; index avg `-0.0428` n `27`; metal avg `0.0348` n `21`; unknown avg `6.0538` n `1338`
- 24h: commodity avg `0.0494` n `13`; crypto_alt avg `-1.1039` n `240`; crypto_major avg `-0.667` n `8`; equity avg `-0.7033` n `198`; fx avg `-0.0339` n `6`; index avg `-0.1184` n `27`; metal avg `0.1151` n `21`; unknown avg `5.3388` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
