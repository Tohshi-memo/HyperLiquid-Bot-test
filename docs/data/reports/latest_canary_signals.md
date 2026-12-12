# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T08:22:25.260505+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0024` n `13`; crypto_alt avg `0.1597` n `240`; crypto_major avg `0.1484` n `8`; equity avg `-0.0365` n `169`; fx avg `0.0` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0181` n `21`; unknown avg `0.4187` n `1231`
- 1h: commodity avg `-0.0181` n `13`; crypto_alt avg `0.0637` n `240`; crypto_major avg `-0.129` n `8`; equity avg `-0.1073` n `169`; fx avg `-0.0079` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0293` n `21`; unknown avg `0.506` n `1229`
- 4h: commodity avg `-0.0875` n `13`; crypto_alt avg `-0.2716` n `240`; crypto_major avg `0.353` n `8`; equity avg `0.0597` n `169`; fx avg `-0.0077` n `6`; index avg `0.0045` n `27`; metal avg `-0.0196` n `21`; unknown avg `0.283` n `1197`
- 24h: commodity avg `-0.756` n `13`; crypto_alt avg `1.6877` n `240`; crypto_major avg `1.8172` n `8`; equity avg `2.5434` n `169`; fx avg `-0.1092` n `6`; index avg `0.3566` n `27`; metal avg `0.2725` n `21`; unknown avg `2.9061` n `1062`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1697`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
