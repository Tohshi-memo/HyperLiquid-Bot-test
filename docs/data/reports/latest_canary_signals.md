# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T22:37:25.340689+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0025` n `13`; crypto_alt avg `-0.0552` n `240`; crypto_major avg `0.0331` n `8`; equity avg `0.0099` n `169`; fx avg `0.0` n `6`; index avg `0.0054` n `27`; metal avg `0.0053` n `21`; unknown avg `0.0157` n `1274`
- 1h: commodity avg `-0.0108` n `13`; crypto_alt avg `-0.1346` n `240`; crypto_major avg `0.14` n `8`; equity avg `0.0481` n `169`; fx avg `-0.0003` n `6`; index avg `0.0122` n `27`; metal avg `0.0072` n `21`; unknown avg `-0.0098` n `1256`
- 4h: commodity avg `-0.0084` n `13`; crypto_alt avg `0.1066` n `240`; crypto_major avg `0.5716` n `8`; equity avg `0.0164` n `169`; fx avg `0.0098` n `6`; index avg `0.008` n `27`; metal avg `0.0156` n `21`; unknown avg `4.1637` n `1180`
- 24h: commodity avg `0.0094` n `13`; crypto_alt avg `-0.2826` n `240`; crypto_major avg `1.2264` n `8`; equity avg `0.468` n `169`; fx avg `0.0039` n `6`; index avg `0.0055` n `27`; metal avg `0.0405` n `21`; unknown avg `1.4668` n `1103`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1593`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1302`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
