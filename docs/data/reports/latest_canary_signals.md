# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T06:37:30.682722+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.6115` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0222` n `13`; crypto_alt avg `-0.3213` n `240`; crypto_major avg `-0.2886` n `8`; equity avg `0.0786` n `188`; fx avg `0.0156` n `6`; index avg `-0.002` n `27`; metal avg `-0.0418` n `21`; unknown avg `-0.1706` n `1292`
- 1h: commodity avg `0.0766` n `13`; crypto_alt avg `-0.3739` n `240`; crypto_major avg `-0.2086` n `8`; equity avg `-0.1359` n `188`; fx avg `0.0146` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0184` n `21`; unknown avg `0.4925` n `1258`
- 4h: commodity avg `0.0428` n `13`; crypto_alt avg `-1.3492` n `240`; crypto_major avg `-1.7125` n `8`; equity avg `-1.2789` n `188`; fx avg `0.0238` n `6`; index avg `-0.101` n `27`; metal avg `-0.2283` n `21`; unknown avg `0.0621` n `1220`
- 24h: commodity avg `0.3679` n `13`; crypto_alt avg `-3.4954` n `240`; crypto_major avg `-3.2178` n `8`; equity avg `-2.3603` n `187`; fx avg `0.0619` n `6`; index avg `-0.1997` n `27`; metal avg `-0.4736` n `21`; unknown avg `0.3248` n `796`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1226`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0721`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
