# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T00:52:27.941318+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.8747` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.7694` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.5935` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.038` n `13`; crypto_alt avg `-0.1877` n `240`; crypto_major avg `0.0207` n `8`; equity avg `-0.17` n `169`; fx avg `0.0346` n `6`; index avg `-0.0489` n `27`; metal avg `0.0516` n `21`; unknown avg `-0.1089` n `1279`
- 1h: commodity avg `-0.0544` n `13`; crypto_alt avg `-0.4266` n `240`; crypto_major avg `-0.1544` n `8`; equity avg `-0.1183` n `169`; fx avg `0.0651` n `6`; index avg `-0.0773` n `27`; metal avg `0.1393` n `21`; unknown avg `0.1936` n `1249`
- 4h: commodity avg `-0.1242` n `13`; crypto_alt avg `-1.7535` n `240`; crypto_major avg `-1.8017` n `8`; equity avg `-0.2082` n `169`; fx avg `0.049` n `6`; index avg `-0.0323` n `27`; metal avg `0.073` n `21`; unknown avg `0.4435` n `1203`
- 24h: commodity avg `-0.3576` n `13`; crypto_alt avg `-3.7559` n `240`; crypto_major avg `-3.6114` n `8`; equity avg `-1.9448` n `169`; fx avg `-0.0066` n `6`; index avg `-0.2293` n `27`; metal avg `-0.8312` n `21`; unknown avg `203.4439` n `983`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1703`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1424`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1225`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1118`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
