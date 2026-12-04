# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T17:52:33.130965+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.6097` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.1637` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.1573` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.3257` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0045` n `13`; crypto_alt avg `0.1054` n `240`; crypto_major avg `-0.105` n `8`; equity avg `0.0975` n `169`; fx avg `-0.0116` n `6`; index avg `0.0092` n `27`; metal avg `-0.0016` n `21`; unknown avg `-0.2119` n `1265`
- 1h: commodity avg `-0.0787` n `13`; crypto_alt avg `-0.6483` n `240`; crypto_major avg `-0.7432` n `8`; equity avg `-0.1046` n `169`; fx avg `-0.0241` n `6`; index avg `-0.0257` n `27`; metal avg `-0.0297` n `21`; unknown avg `2.8513` n `1251`
- 4h: commodity avg `-0.084` n `13`; crypto_alt avg `-2.7883` n `240`; crypto_major avg `-3.2413` n `8`; equity avg `-0.9156` n `169`; fx avg `0.0126` n `6`; index avg `-0.0776` n `27`; metal avg `0.3684` n `21`; unknown avg `41.0671` n `1237`
- 24h: commodity avg `-0.9087` n `13`; crypto_alt avg `-4.2248` n `240`; crypto_major avg `-4.6504` n `8`; equity avg `-3.6169` n `169`; fx avg `0.0264` n `6`; index avg `-0.4354` n `27`; metal avg `0.05` n `21`; unknown avg `443.2994` n `1093`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0977`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
