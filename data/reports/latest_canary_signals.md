# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T13:07:36.997346+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.91` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0153` n `13`; crypto_alt avg `-0.0126` n `240`; crypto_major avg `-0.0026` n `8`; equity avg `-0.0285` n `212`; fx avg `-0.0676` n `6`; index avg `-0.0053` n `27`; metal avg `0.0012` n `21`; unknown avg `2.0211` n `1530`
- 1h: commodity avg `0.1609` n `13`; crypto_alt avg `-0.2205` n `240`; crypto_major avg `-0.2775` n `8`; equity avg `-0.0533` n `212`; fx avg `-0.0571` n `6`; index avg `-0.0057` n `27`; metal avg `-0.003` n `21`; unknown avg `8.002` n `1530`
- 4h: commodity avg `0.821` n `13`; crypto_alt avg `-0.0396` n `240`; crypto_major avg `-0.0232` n `8`; equity avg `0.0164` n `212`; fx avg `-0.0669` n `6`; index avg `0.0044` n `27`; metal avg `0.0443` n `21`; unknown avg `76.7263` n `1501`
- 24h: commodity avg `2.9534` n `13`; crypto_alt avg `-5.1754` n `240`; crypto_major avg `-4.4629` n `8`; equity avg `-2.2855` n `212`; fx avg `-0.0912` n `6`; index avg `-0.3321` n `27`; metal avg `-0.1713` n `21`; unknown avg `71.1219` n `1059`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3348`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1996`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1957`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.188`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1721`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.146`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1413`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1261`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1118`, n `668`, weak_sample_signal
