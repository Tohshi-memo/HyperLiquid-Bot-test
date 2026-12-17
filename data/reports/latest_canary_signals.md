# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T19:25:14.693985+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0284` n `13`; crypto_alt avg `0.0044` n `240`; crypto_major avg `0.0688` n `8`; equity avg `-0.0385` n `170`; fx avg `0.0047` n `6`; index avg `0.0116` n `27`; metal avg `0.0509` n `21`; unknown avg `-0.1365` n `1279`
- 1h: commodity avg `0.0579` n `13`; crypto_alt avg `-0.0513` n `240`; crypto_major avg `-0.2094` n `8`; equity avg `0.0232` n `170`; fx avg `0.011` n `6`; index avg `0.0072` n `27`; metal avg `-0.0247` n `21`; unknown avg `3.3285` n `1259`
- 4h: commodity avg `0.1709` n `13`; crypto_alt avg `1.4486` n `240`; crypto_major avg `1.1476` n `8`; equity avg `1.05` n `170`; fx avg `0.0382` n `6`; index avg `0.158` n `27`; metal avg `0.2803` n `21`; unknown avg `97.1928` n `1244`
- 24h: commodity avg `0.321` n `13`; crypto_alt avg `6.0905` n `240`; crypto_major avg `6.0608` n `8`; equity avg `5.4244` n `170`; fx avg `-0.1267` n `6`; index avg `0.5057` n `27`; metal avg `0.8911` n `21`; unknown avg `115.4988` n `1096`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1937`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1881`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1797`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1638`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1581`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1556`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0645`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0567`, n `668`, weak_sample_signal
