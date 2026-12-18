# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T05:07:29.144766+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0709` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.028` n `13`; crypto_alt avg `-0.1709` n `240`; crypto_major avg `-0.122` n `8`; equity avg `-0.0199` n `170`; fx avg `-0.0016` n `6`; index avg `0.0029` n `27`; metal avg `0.0175` n `21`; unknown avg `-0.1283` n `1261`
- 1h: commodity avg `-0.0076` n `13`; crypto_alt avg `-0.1187` n `240`; crypto_major avg `-0.3096` n `8`; equity avg `-0.1054` n `170`; fx avg `-0.0214` n `6`; index avg `0.0018` n `27`; metal avg `-0.0154` n `21`; unknown avg `-0.2717` n `1261`
- 4h: commodity avg `-0.0242` n `13`; crypto_alt avg `-0.7198` n `240`; crypto_major avg `-1.1354` n `8`; equity avg `-0.7475` n `170`; fx avg `0.0017` n `6`; index avg `-0.0645` n `27`; metal avg `-0.1469` n `21`; unknown avg `5.7787` n `1245`
- 24h: commodity avg `-0.1071` n `13`; crypto_alt avg `1.5977` n `240`; crypto_major avg `-0.0336` n `8`; equity avg `1.7287` n `170`; fx avg `-0.0777` n `6`; index avg `0.2666` n `27`; metal avg `0.0909` n `21`; unknown avg `513.3445` n `1098`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1525`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1441`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1328`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1252`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1233`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1033`, n `668`, weak_sample_signal
