# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T23:37:53.513885+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0291` n `13`; crypto_alt avg `0.1153` n `240`; crypto_major avg `0.0289` n `8`; equity avg `0.0194` n `212`; fx avg `0.0054` n `6`; index avg `0.0018` n `27`; metal avg `-0.0012` n `21`; unknown avg `0.215` n `1558`
- 1h: commodity avg `0.1152` n `13`; crypto_alt avg `-0.1008` n `240`; crypto_major avg `-0.205` n `8`; equity avg `-0.0815` n `212`; fx avg `0.0073` n `6`; index avg `-0.0073` n `27`; metal avg `-0.0219` n `21`; unknown avg `0.873` n `1516`
- 4h: commodity avg `0.3855` n `13`; crypto_alt avg `-0.1422` n `240`; crypto_major avg `0.3254` n `8`; equity avg `0.0054` n `212`; fx avg `0.0004` n `6`; index avg `-0.0022` n `27`; metal avg `0.0079` n `21`; unknown avg `0.2956` n `1274`
- 24h: commodity avg `1.9407` n `13`; crypto_alt avg `-1.5496` n `240`; crypto_major avg `-0.5513` n `8`; equity avg `-1.3133` n `212`; fx avg `-0.0342` n `6`; index avg `-0.164` n `27`; metal avg `-0.1648` n `21`; unknown avg `160.0062` n `1025`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2382`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1681`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.153`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1493`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.143`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1279`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1222`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1204`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
