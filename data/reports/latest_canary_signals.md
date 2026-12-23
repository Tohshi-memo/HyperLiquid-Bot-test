# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T15:37:30.837306+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1562` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0448` n `13`; crypto_alt avg `0.2048` n `240`; crypto_major avg `0.2428` n `8`; equity avg `0.1285` n `191`; fx avg `0.006` n `6`; index avg `0.0064` n `27`; metal avg `0.0274` n `21`; unknown avg `3.98` n `1371`
- 1h: commodity avg `0.0771` n `13`; crypto_alt avg `0.0338` n `240`; crypto_major avg `0.04` n `8`; equity avg `0.3942` n `191`; fx avg `-0.0104` n `6`; index avg `0.0342` n `27`; metal avg `-0.0336` n `21`; unknown avg `2.3502` n `1349`
- 4h: commodity avg `-0.072` n `13`; crypto_alt avg `-0.6523` n `240`; crypto_major avg `-1.1805` n `8`; equity avg `-0.2016` n `191`; fx avg `-0.0108` n `6`; index avg `-0.0243` n `27`; metal avg `-0.1832` n `21`; unknown avg `72.9456` n `1337`
- 24h: commodity avg `-0.9608` n `13`; crypto_alt avg `1.2065` n `240`; crypto_major avg `1.1606` n `8`; equity avg `0.0712` n `189`; fx avg `-0.0772` n `6`; index avg `0.057` n `27`; metal avg `-0.2203` n `21`; unknown avg `2.4871` n `1117`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1914`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1448`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.103`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0582`, n `668`, weak_sample_signal
