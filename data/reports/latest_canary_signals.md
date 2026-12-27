# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T08:42:59.630809+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0107` n `13`; crypto_alt avg `0.3197` n `240`; crypto_major avg `0.2455` n `8`; equity avg `0.0119` n `206`; fx avg `0.0` n `6`; index avg `0.0021` n `27`; metal avg `-0.0034` n `21`; unknown avg `0.5461` n `1373`
- 1h: commodity avg `0.0275` n `13`; crypto_alt avg `0.2863` n `240`; crypto_major avg `0.2543` n `8`; equity avg `0.0197` n `206`; fx avg `0.0008` n `6`; index avg `-0.0002` n `27`; metal avg `0.0039` n `21`; unknown avg `0.8188` n `1313`
- 4h: commodity avg `0.0142` n `13`; crypto_alt avg `0.8021` n `240`; crypto_major avg `0.8306` n `8`; equity avg `0.1113` n `206`; fx avg `0.0191` n `6`; index avg `0.0106` n `27`; metal avg `0.0241` n `21`; unknown avg `2.5043` n `1285`
- 24h: commodity avg `-0.0421` n `13`; crypto_alt avg `0.2111` n `240`; crypto_major avg `0.7974` n `8`; equity avg `0.5146` n `203`; fx avg `-0.026` n `6`; index avg `0.0115` n `27`; metal avg `0.0582` n `21`; unknown avg `156.2906` n `1047`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
