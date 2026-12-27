# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T08:37:32.507166+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0062` n `13`; crypto_alt avg `0.2806` n `240`; crypto_major avg `0.1353` n `8`; equity avg `0.0022` n `206`; fx avg `-0.0029` n `6`; index avg `0.002` n `27`; metal avg `-0.0032` n `21`; unknown avg `0.1935` n `1373`
- 1h: commodity avg `0.023` n `13`; crypto_alt avg `0.2471` n `240`; crypto_major avg `0.144` n `8`; equity avg `0.0099` n `206`; fx avg `-0.0021` n `6`; index avg `-0.0004` n `27`; metal avg `0.004` n `21`; unknown avg `0.6994` n `1313`
- 4h: commodity avg `0.0097` n `13`; crypto_alt avg `0.7627` n `240`; crypto_major avg `0.7196` n `8`; equity avg `0.1014` n `206`; fx avg `0.0162` n `6`; index avg `0.0105` n `27`; metal avg `0.0243` n `21`; unknown avg `2.176` n `1285`
- 24h: commodity avg `-0.0466` n `13`; crypto_alt avg `0.168` n `240`; crypto_major avg `0.6862` n `8`; equity avg `0.5057` n `203`; fx avg `-0.0289` n `6`; index avg `0.0114` n `27`; metal avg `0.0584` n `21`; unknown avg `156.2865` n `1047`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
