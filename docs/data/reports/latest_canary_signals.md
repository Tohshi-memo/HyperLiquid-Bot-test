# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T01:37:25.952853+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1976` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0392` n `13`; crypto_alt avg `0.0692` n `240`; crypto_major avg `0.205` n `8`; equity avg `-0.1319` n `170`; fx avg `0.0337` n `6`; index avg `-0.0123` n `27`; metal avg `0.0283` n `21`; unknown avg `0.636` n `1279`
- 1h: commodity avg `0.0159` n `13`; crypto_alt avg `0.1901` n `240`; crypto_major avg `0.3499` n `8`; equity avg `-0.1943` n `170`; fx avg `0.0549` n `6`; index avg `-0.0284` n `27`; metal avg `0.0593` n `21`; unknown avg `0.356` n `1261`
- 4h: commodity avg `0.0125` n `13`; crypto_alt avg `-0.5031` n `240`; crypto_major avg `-1.3303` n `8`; equity avg `-0.9635` n `170`; fx avg `0.0294` n `6`; index avg `-0.1327` n `27`; metal avg `0.0172` n `21`; unknown avg `20.2639` n `1227`
- 24h: commodity avg `0.176` n `13`; crypto_alt avg `4.0662` n `240`; crypto_major avg `1.7541` n `8`; equity avg `2.7468` n `170`; fx avg `-0.0861` n `6`; index avg `0.284` n `27`; metal avg `0.4753` n `21`; unknown avg `286.3745` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.2016`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1711`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1658`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1627`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
