# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T04:37:38.485371+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.5777` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0038` n `13`; crypto_alt avg `0.2082` n `240`; crypto_major avg `0.3055` n `8`; equity avg `0.3716` n `169`; fx avg `-0.0092` n `6`; index avg `0.0473` n `27`; metal avg `-0.0023` n `21`; unknown avg `158.4808` n `1263`
- 1h: commodity avg `-0.0104` n `13`; crypto_alt avg `-0.3418` n `240`; crypto_major avg `-0.9216` n `8`; equity avg `-0.0499` n `169`; fx avg `-0.0016` n `6`; index avg `-0.0174` n `27`; metal avg `-0.0679` n `21`; unknown avg `7.9118` n `1243`
- 4h: commodity avg `-0.1549` n `13`; crypto_alt avg `-1.2459` n `240`; crypto_major avg `-1.9423` n `8`; equity avg `-2.8082` n `169`; fx avg `0.0094` n `6`; index avg `-0.3646` n `27`; metal avg `-0.4945` n `21`; unknown avg `10.4446` n `1223`
- 24h: commodity avg `-0.4779` n `13`; crypto_alt avg `-3.6615` n `240`; crypto_major avg `-5.2072` n `8`; equity avg `-1.1916` n `169`; fx avg `-0.0381` n `6`; index avg `-0.2364` n `27`; metal avg `-0.4247` n `21`; unknown avg `415.5784` n `1012`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0675`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0621`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
