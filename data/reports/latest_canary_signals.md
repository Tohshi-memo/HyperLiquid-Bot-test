# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T05:37:34.591064+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.9721` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.7806` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0195` n `13`; crypto_alt avg `-0.368` n `240`; crypto_major avg `-0.2724` n `8`; equity avg `-0.2383` n `169`; fx avg `0.0089` n `6`; index avg `-0.0427` n `27`; metal avg `-0.1164` n `21`; unknown avg `-0.0005` n `1265`
- 1h: commodity avg `-0.0767` n `13`; crypto_alt avg `-0.5147` n `240`; crypto_major avg `-0.8245` n `8`; equity avg `-1.361` n `169`; fx avg `0.014` n `6`; index avg `-0.1433` n `27`; metal avg `-0.2878` n `21`; unknown avg `0.5853` n `1253`
- 4h: commodity avg `-0.2748` n `13`; crypto_alt avg `-1.1438` n `240`; crypto_major avg `-2.2679` n `8`; equity avg `-4.24` n `169`; fx avg `0.0173` n `6`; index avg `-0.4873` n `27`; metal avg `-0.8569` n `21`; unknown avg `240.6121` n `1235`
- 24h: commodity avg `-0.4471` n `13`; crypto_alt avg `-2.7417` n `240`; crypto_major avg `-4.0934` n `8`; equity avg `-2.2254` n `169`; fx avg `-0.0624` n `6`; index avg `-0.3679` n `27`; metal avg `-0.581` n `21`; unknown avg `465.8189` n `1012`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.06`, n `668`, weak_sample_signal
