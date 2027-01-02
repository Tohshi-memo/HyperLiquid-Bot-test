# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T13:37:30.180245+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.88` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0729` n `13`; crypto_alt avg `-0.0623` n `240`; crypto_major avg `0.0461` n `8`; equity avg `0.1052` n `212`; fx avg `0.0061` n `6`; index avg `0.0224` n `27`; metal avg `0.0006` n `21`; unknown avg `0.1496` n `1556`
- 1h: commodity avg `-0.0266` n `13`; crypto_alt avg `0.0448` n `240`; crypto_major avg `0.1871` n `8`; equity avg `0.1475` n `212`; fx avg `-0.0149` n `6`; index avg `0.0265` n `27`; metal avg `0.0217` n `21`; unknown avg `0.3026` n `1532`
- 4h: commodity avg `0.6807` n `13`; crypto_alt avg `0.077` n `240`; crypto_major avg `0.2279` n `8`; equity avg `0.1432` n `212`; fx avg `-0.0067` n `6`; index avg `0.0195` n `27`; metal avg `0.0577` n `21`; unknown avg `7.5116` n `1499`
- 24h: commodity avg `2.9159` n `13`; crypto_alt avg `-5.2866` n `240`; crypto_major avg `-4.5444` n `8`; equity avg `-2.1213` n `212`; fx avg `-0.0312` n `6`; index avg `-0.3012` n `27`; metal avg `-0.1302` n `21`; unknown avg `154.6694` n `1057`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3316`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1997`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1951`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1871`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1719`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1443`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1394`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1096`, n `668`, weak_sample_signal
