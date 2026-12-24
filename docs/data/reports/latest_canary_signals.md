# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T19:22:54.978507+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.7914` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7472` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0066` n `13`; crypto_alt avg `-0.0096` n `240`; crypto_major avg `0.0309` n `8`; equity avg `0.0021` n `198`; fx avg `-0.0054` n `6`; index avg `0.002` n `27`; metal avg `0.0014` n `21`; unknown avg `1.3676` n `1366`
- 1h: commodity avg `-0.0069` n `13`; crypto_alt avg `-0.6068` n `240`; crypto_major avg `-0.6799` n `8`; equity avg `0.0485` n `198`; fx avg `-0.0099` n `6`; index avg `0.0101` n `27`; metal avg `0.0181` n `21`; unknown avg `2.1963` n `1346`
- 4h: commodity avg `-0.0698` n `13`; crypto_alt avg `-1.3431` n `240`; crypto_major avg `-1.8536` n `8`; equity avg `-0.4918` n `198`; fx avg `-0.0337` n `6`; index avg `-0.0622` n `27`; metal avg `-0.1064` n `21`; unknown avg `3.7214` n `1332`
- 24h: commodity avg `-0.4535` n `13`; crypto_alt avg `1.63` n `240`; crypto_major avg `1.5345` n `8`; equity avg `0.9243` n `197`; fx avg `0.0676` n `6`; index avg `0.0474` n `27`; metal avg `0.4331` n `21`; unknown avg `26.4072` n `1073`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1355`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1347`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0677`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.065`, n `668`, weak_sample_signal
