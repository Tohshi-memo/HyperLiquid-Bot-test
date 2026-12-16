# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T01:37:25.050998+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2174` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0914` n `13`; crypto_alt avg `-0.0501` n `240`; crypto_major avg `-0.1815` n `8`; equity avg `-0.1833` n `169`; fx avg `-0.0094` n `6`; index avg `-0.0041` n `27`; metal avg `-0.0465` n `21`; unknown avg `0.5667` n `1280`
- 1h: commodity avg `0.214` n `13`; crypto_alt avg `-0.0535` n `240`; crypto_major avg `-0.1565` n `8`; equity avg `-0.2692` n `169`; fx avg `-0.0236` n `6`; index avg `-0.0037` n `27`; metal avg `-0.1323` n `21`; unknown avg `3.0349` n `1264`
- 4h: commodity avg `0.1864` n `13`; crypto_alt avg `-0.2926` n `240`; crypto_major avg `-1.3242` n `8`; equity avg `-1.0093` n `169`; fx avg `0.1152` n `6`; index avg `-0.1068` n `27`; metal avg `-0.242` n `21`; unknown avg `1.4973` n `1240`
- 24h: commodity avg `0.0372` n `13`; crypto_alt avg `0.2534` n `240`; crypto_major avg `-0.6324` n `8`; equity avg `-1.3123` n `169`; fx avg `0.2614` n `6`; index avg `-0.2619` n `27`; metal avg `0.1444` n `21`; unknown avg `44.285` n `1133`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1678`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1565`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1485`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1397`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1329`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1249`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1239`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
