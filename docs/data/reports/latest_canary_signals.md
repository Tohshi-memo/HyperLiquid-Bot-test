# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T16:07:33.706348+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.66` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0026` n `13`; crypto_alt avg `-0.1672` n `240`; crypto_major avg `-0.0829` n `8`; equity avg `0.0911` n `212`; fx avg `0.0012` n `6`; index avg `0.0168` n `27`; metal avg `-0.0051` n `21`; unknown avg `2.0146` n `1516`
- 1h: commodity avg `-0.0508` n `13`; crypto_alt avg `0.2034` n `240`; crypto_major avg `0.6311` n `8`; equity avg `0.1102` n `212`; fx avg `0.0081` n `6`; index avg `0.0123` n `27`; metal avg `0.0384` n `21`; unknown avg `5.3828` n `1516`
- 4h: commodity avg `0.2546` n `13`; crypto_alt avg `-0.3758` n `240`; crypto_major avg `-0.4877` n `8`; equity avg `-0.2915` n `212`; fx avg `-0.0114` n `6`; index avg `-0.0447` n `27`; metal avg `-0.0436` n `21`; unknown avg `4.357` n `1512`
- 24h: commodity avg `3.1011` n `13`; crypto_alt avg `-5.1202` n `240`; crypto_major avg `-4.4758` n `8`; equity avg `-2.4468` n `212`; fx avg `-0.057` n `6`; index avg `-0.3281` n `27`; metal avg `-0.2288` n `21`; unknown avg `3.1175` n `1055`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3304`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.2042`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.2008`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1945`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1764`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.151`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1469`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1246`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1071`, n `668`, weak_sample_signal
