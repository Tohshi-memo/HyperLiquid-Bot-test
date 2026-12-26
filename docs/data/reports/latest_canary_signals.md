# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T11:07:45.305171+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0048` n `13`; crypto_alt avg `0.2272` n `240`; crypto_major avg `0.2704` n `8`; equity avg `0.0274` n `198`; fx avg `0.0001` n `6`; index avg `0.0015` n `27`; metal avg `0.003` n `21`; unknown avg `0.8761` n `1358`
- 1h: commodity avg `0.0148` n `13`; crypto_alt avg `0.364` n `240`; crypto_major avg `0.8669` n `8`; equity avg `0.1064` n `198`; fx avg `0.0039` n `6`; index avg `0.0059` n `27`; metal avg `0.0081` n `21`; unknown avg `11.524` n `1358`
- 4h: commodity avg `-0.0372` n `13`; crypto_alt avg `-0.2373` n `240`; crypto_major avg `0.7324` n `8`; equity avg `0.0794` n `198`; fx avg `0.0012` n `6`; index avg `0.0061` n `27`; metal avg `0.0219` n `21`; unknown avg `137.4685` n `1278`
- 24h: commodity avg `0.062` n `13`; crypto_alt avg `-1.4456` n `240`; crypto_major avg `-1.6534` n `8`; equity avg `-0.2191` n `198`; fx avg `0.0204` n `6`; index avg `-0.021` n `27`; metal avg `0.0327` n `21`; unknown avg `162.7302` n `1042`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
