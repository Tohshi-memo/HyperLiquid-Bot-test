# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T11:52:28.175458+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.81` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.1044` n `13`; crypto_alt avg `0.1511` n `240`; crypto_major avg `0.0014` n `8`; equity avg `0.0798` n `212`; fx avg `-0.0013` n `6`; index avg `0.0138` n `27`; metal avg `0.022` n `21`; unknown avg `1.0626` n `1548`
- 1h: commodity avg `0.1935` n `13`; crypto_alt avg `0.0065` n `240`; crypto_major avg `0.2076` n `8`; equity avg `0.0693` n `212`; fx avg `0.0055` n `6`; index avg `0.005` n `27`; metal avg `0.0449` n `21`; unknown avg `0.7928` n `1522`
- 4h: commodity avg `1.0018` n `13`; crypto_alt avg `0.4055` n `240`; crypto_major avg `0.6702` n `8`; equity avg `0.057` n `212`; fx avg `-0.0176` n `6`; index avg `-0.014` n `27`; metal avg `0.0552` n `21`; unknown avg `7.153` n `1357`
- 24h: commodity avg `2.7719` n `13`; crypto_alt avg `-4.8529` n `240`; crypto_major avg `-4.037` n `8`; equity avg `-2.167` n `212`; fx avg `-0.0328` n `6`; index avg `-0.3213` n `27`; metal avg `-0.1768` n `21`; unknown avg `1.5728` n `1053`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3301`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1893`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1845`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1741`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1677`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.146`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.14`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1279`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
