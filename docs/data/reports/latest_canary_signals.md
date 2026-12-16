# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T01:52:27.714561+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2207` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0259` n `13`; crypto_alt avg `0.0665` n `240`; crypto_major avg `-0.0045` n `8`; equity avg `0.1097` n `169`; fx avg `0.0357` n `6`; index avg `0.0154` n `27`; metal avg `0.0099` n `21`; unknown avg `0.0265` n `1278`
- 1h: commodity avg `0.1209` n `13`; crypto_alt avg `0.2807` n `240`; crypto_major avg `0.2976` n `8`; equity avg `-0.1774` n `169`; fx avg `0.0375` n `6`; index avg `0.004` n `27`; metal avg `-0.1733` n `21`; unknown avg `0.6229` n `1264`
- 4h: commodity avg `0.1304` n `13`; crypto_alt avg `-0.1997` n `240`; crypto_major avg `-1.3259` n `8`; equity avg `-0.985` n `169`; fx avg `0.1598` n `6`; index avg `-0.1052` n `27`; metal avg `-0.237` n `21`; unknown avg `4.2065` n `1240`
- 24h: commodity avg `-0.0512` n `13`; crypto_alt avg `0.3309` n `240`; crypto_major avg `-0.7563` n `8`; equity avg `-1.3359` n `169`; fx avg `0.292` n `6`; index avg `-0.2387` n `27`; metal avg `0.1254` n `21`; unknown avg `44.938` n `1135`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1684`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1576`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1498`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1424`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1372`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.125`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1245`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1119`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
