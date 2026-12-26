# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T04:22:29.626403+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.7799` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.7638` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.5375` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.1545` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0028` n `13`; crypto_alt avg `-0.2745` n `240`; crypto_major avg `-0.2309` n `8`; equity avg `-0.0335` n `198`; fx avg `0.0035` n `6`; index avg `-0.0001` n `27`; metal avg `0.0015` n `21`; unknown avg `0.2745` n `1374`
- 1h: commodity avg `0.0017` n `13`; crypto_alt avg `-0.8168` n `240`; crypto_major avg `-1.1666` n `8`; equity avg `-0.1326` n `198`; fx avg `0.0001` n `6`; index avg `-0.0121` n `27`; metal avg `-0.0055` n `21`; unknown avg `3.0726` n `1344`
- 4h: commodity avg `-0.0687` n `13`; crypto_alt avg `-0.9073` n `240`; crypto_major avg `-1.7796` n `8`; equity avg `-0.2421` n `198`; fx avg `0.0116` n `6`; index avg `-0.0158` n `27`; metal avg `0.0003` n `21`; unknown avg `9.3326` n `1332`
- 24h: commodity avg `0.1019` n `13`; crypto_alt avg `-0.724` n `240`; crypto_major avg `-1.5952` n `8`; equity avg `-0.3873` n `198`; fx avg `0.0238` n `6`; index avg `-0.0511` n `27`; metal avg `0.0359` n `21`; unknown avg `10.3711` n `1068`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
