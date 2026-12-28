# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T08:37:47.432392+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.76` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.0074` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0286` n `13`; crypto_alt avg `0.0535` n `240`; crypto_major avg `-0.0347` n `8`; equity avg `0.1417` n `206`; fx avg `0.0095` n `6`; index avg `0.0081` n `27`; metal avg `-0.0138` n `21`; unknown avg `0.4833` n `1376`
- 1h: commodity avg `-0.0446` n `13`; crypto_alt avg `-0.2928` n `240`; crypto_major avg `0.0139` n `8`; equity avg `0.1489` n `206`; fx avg `0.0218` n `6`; index avg `0.0199` n `27`; metal avg `0.0229` n `21`; unknown avg `2.4266` n `1214`
- 4h: commodity avg `-0.1113` n `13`; crypto_alt avg `-1.0968` n `240`; crypto_major avg `-1.0523` n `8`; equity avg `-1.13` n `206`; fx avg `0.0817` n `6`; index avg `-0.0449` n `27`; metal avg `-0.1149` n `21`; unknown avg `5.3056` n `1190`
- 24h: commodity avg `-0.4841` n `13`; crypto_alt avg `-3.9653` n `240`; crypto_major avg `-3.3141` n `8`; equity avg `-2.253` n `206`; fx avg `0.1079` n `6`; index avg `-0.1519` n `27`; metal avg `-0.4047` n `21`; unknown avg `163.793` n `1059`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1388`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1335`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1219`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1116`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1025`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0995`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0902`, n `668`, weak_sample_signal
