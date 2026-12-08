# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T15:52:33.227513+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.8712` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7804` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0078` n `13`; crypto_alt avg `0.264` n `240`; crypto_major avg `0.1699` n `8`; equity avg `0.1437` n `169`; fx avg `0.0305` n `6`; index avg `0.0091` n `27`; metal avg `0.0177` n `21`; unknown avg `0.0519` n `1270`
- 1h: commodity avg `-0.1071` n `13`; crypto_alt avg `-0.2811` n `240`; crypto_major avg `-0.5079` n `8`; equity avg `-0.9238` n `169`; fx avg `0.037` n `6`; index avg `-0.0978` n `27`; metal avg `-0.1699` n `21`; unknown avg `0.9355` n `1258`
- 4h: commodity avg `-0.0792` n `13`; crypto_alt avg `-1.1687` n `240`; crypto_major avg `-1.985` n `8`; equity avg `-1.6096` n `169`; fx avg `0.0732` n `6`; index avg `-0.1138` n `27`; metal avg `-0.2046` n `21`; unknown avg `1.8089` n `1242`
- 24h: commodity avg `-0.4056` n `13`; crypto_alt avg `0.2165` n `240`; crypto_major avg `-2.5103` n `8`; equity avg `3.5132` n `169`; fx avg `0.1302` n `6`; index avg `0.0709` n `27`; metal avg `-0.0858` n `21`; unknown avg `10.2398` n `1138`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1379`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0993`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
