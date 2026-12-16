# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T07:22:27.469934+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0022` n `13`; crypto_alt avg `0.1353` n `240`; crypto_major avg `0.5115` n `8`; equity avg `0.1262` n `169`; fx avg `-0.0164` n `6`; index avg `0.0026` n `27`; metal avg `0.0101` n `21`; unknown avg `0.8336` n `1282`
- 1h: commodity avg `0.094` n `13`; crypto_alt avg `-0.2473` n `240`; crypto_major avg `-0.332` n `8`; equity avg `-0.0438` n `169`; fx avg `-0.008` n `6`; index avg `-0.0209` n `27`; metal avg `0.0402` n `21`; unknown avg `0.0669` n `1256`
- 4h: commodity avg `-0.0081` n `13`; crypto_alt avg `-0.8906` n `240`; crypto_major avg `-0.6354` n `8`; equity avg `0.3954` n `169`; fx avg `-0.0505` n `6`; index avg `-0.0526` n `27`; metal avg `-0.0634` n `21`; unknown avg `0.693` n `1222`
- 24h: commodity avg `-0.1105` n `13`; crypto_alt avg `1.2491` n `240`; crypto_major avg `1.4542` n `8`; equity avg `0.2207` n `169`; fx avg `0.1176` n `6`; index avg `-0.131` n `27`; metal avg `-0.1974` n `21`; unknown avg `45.4123` n `1118`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1622`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1536`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1529`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1289`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1257`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1218`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1159`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
