# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T03:52:26.894208+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0275` n `13`; crypto_alt avg `-0.1864` n `240`; crypto_major avg `-0.0878` n `8`; equity avg `-0.0387` n `169`; fx avg `0.0076` n `6`; index avg `-0.0231` n `27`; metal avg `0.0406` n `21`; unknown avg `-0.1741` n `1276`
- 1h: commodity avg `-0.0565` n `13`; crypto_alt avg `0.2348` n `240`; crypto_major avg `0.2994` n `8`; equity avg `1.021` n `169`; fx avg `-0.0178` n `6`; index avg `0.0868` n `27`; metal avg `0.1047` n `21`; unknown avg `-0.0246` n `1264`
- 4h: commodity avg `0.2441` n `13`; crypto_alt avg `1.6917` n `240`; crypto_major avg `1.1673` n `8`; equity avg `1.7504` n `169`; fx avg `0.1018` n `6`; index avg `0.241` n `27`; metal avg `0.0466` n `21`; unknown avg `16.3045` n `1244`
- 24h: commodity avg `0.0283` n `13`; crypto_alt avg `1.4666` n `240`; crypto_major avg `0.7208` n `8`; equity avg `0.5727` n `169`; fx avg `0.1798` n `6`; index avg `0.0045` n `27`; metal avg `0.1064` n `21`; unknown avg `44.9349` n `1125`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1503`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1494`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
