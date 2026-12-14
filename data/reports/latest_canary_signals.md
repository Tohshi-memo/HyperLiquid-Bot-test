# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T21:37:27.159744+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.003` n `13`; crypto_alt avg `0.1389` n `240`; crypto_major avg `0.2013` n `8`; equity avg `0.1806` n `169`; fx avg `0.0031` n `6`; index avg `0.0247` n `27`; metal avg `0.0048` n `21`; unknown avg `0.0189` n `1269`
- 1h: commodity avg `-0.0392` n `13`; crypto_alt avg `-0.0559` n `240`; crypto_major avg `-0.2352` n `8`; equity avg `-0.201` n `169`; fx avg `-0.0054` n `6`; index avg `-0.0053` n `27`; metal avg `-0.0455` n `21`; unknown avg `2.5199` n `1227`
- 4h: commodity avg `-0.0859` n `13`; crypto_alt avg `-0.8871` n `240`; crypto_major avg `-0.8335` n `8`; equity avg `-0.118` n `169`; fx avg `0.0126` n `6`; index avg `0.0014` n `27`; metal avg `-0.0358` n `21`; unknown avg `10.9538` n `1207`
- 24h: commodity avg `-0.1725` n `13`; crypto_alt avg `-2.0328` n `240`; crypto_major avg `-2.2198` n `8`; equity avg `-1.8277` n `169`; fx avg `-0.1318` n `6`; index avg `-0.1568` n `27`; metal avg `-0.9044` n `21`; unknown avg `0.0938` n `989`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1421`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1239`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1109`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
