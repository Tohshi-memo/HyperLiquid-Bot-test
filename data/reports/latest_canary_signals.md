# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T15:52:50.130378+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0037` n `13`; crypto_alt avg `0.3684` n `240`; crypto_major avg `0.5228` n `8`; equity avg `0.2152` n `196`; fx avg `-0.003` n `6`; index avg `0.0148` n `27`; metal avg `0.0257` n `21`; unknown avg `0.7613` n `1368`
- 1h: commodity avg `0.0163` n `13`; crypto_alt avg `0.3265` n `240`; crypto_major avg `0.5059` n `8`; equity avg `-0.1718` n `196`; fx avg `0.0057` n `6`; index avg `-0.0202` n `27`; metal avg `-0.0058` n `21`; unknown avg `2.0933` n `1346`
- 4h: commodity avg `-0.123` n `13`; crypto_alt avg `-0.2116` n `240`; crypto_major avg `-0.6451` n `8`; equity avg `0.0392` n `196`; fx avg `-0.0205` n `6`; index avg `-0.0062` n `27`; metal avg `-0.1346` n `21`; unknown avg `73.229` n `1334`
- 24h: commodity avg `-0.9519` n `13`; crypto_alt avg `1.4785` n `240`; crypto_major avg `1.6661` n `8`; equity avg `0.3455` n `194`; fx avg `-0.0687` n `6`; index avg `0.0693` n `27`; metal avg `-0.1485` n `21`; unknown avg `2.1375` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1884`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1406`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0571`, n `668`, weak_sample_signal
