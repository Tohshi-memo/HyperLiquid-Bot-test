# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T12:07:31.154535+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0455` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0374` n `13`; crypto_alt avg `-0.1599` n `240`; crypto_major avg `-0.4274` n `8`; equity avg `-0.4264` n `169`; fx avg `-0.0093` n `6`; index avg `-0.0383` n `27`; metal avg `-0.053` n `21`; unknown avg `-0.3088` n `1238`
- 1h: commodity avg `-0.1656` n `13`; crypto_alt avg `-0.3402` n `240`; crypto_major avg `-0.7531` n `8`; equity avg `-0.2006` n `169`; fx avg `0.0086` n `6`; index avg `-0.016` n `27`; metal avg `-0.1365` n `21`; unknown avg `129.4743` n `1242`
- 4h: commodity avg `-0.3595` n `13`; crypto_alt avg `-0.5627` n `240`; crypto_major avg `-1.0705` n `8`; equity avg `-0.6257` n `169`; fx avg `0.0343` n `6`; index avg `-0.025` n `27`; metal avg `-0.2908` n `21`; unknown avg `662.6552` n `1090`
- 24h: commodity avg `-0.2137` n `13`; crypto_alt avg `2.2795` n `240`; crypto_major avg `3.2266` n `8`; equity avg `-0.8898` n `169`; fx avg `-0.0388` n `6`; index avg `0.0068` n `27`; metal avg `-0.2203` n `21`; unknown avg `0.4379` n `1027`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1473`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1261`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0902`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
