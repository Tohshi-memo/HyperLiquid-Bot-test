# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T10:52:29.582006+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.86` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0308` n `13`; crypto_alt avg `0.029` n `240`; crypto_major avg `-0.082` n `8`; equity avg `-0.0787` n `212`; fx avg `-0.0041` n `6`; index avg `-0.0045` n `27`; metal avg `0.0044` n `21`; unknown avg `0.5675` n `1547`
- 1h: commodity avg `0.2971` n `13`; crypto_alt avg `0.2691` n `240`; crypto_major avg `0.1779` n `8`; equity avg `0.0161` n `212`; fx avg `-0.0049` n `6`; index avg `-0.0074` n `27`; metal avg `0.0046` n `21`; unknown avg `-0.0755` n `1521`
- 4h: commodity avg `0.7931` n `13`; crypto_alt avg `0.1567` n `240`; crypto_major avg `0.1195` n `8`; equity avg `-0.32` n `212`; fx avg `-0.0202` n `6`; index avg `-0.0526` n `27`; metal avg `-0.0031` n `21`; unknown avg `9.4865` n `1361`
- 24h: commodity avg `2.5556` n `13`; crypto_alt avg `-4.583` n `240`; crypto_major avg `-4.2509` n `8`; equity avg `-2.2186` n `212`; fx avg `-0.0359` n `6`; index avg `-0.3256` n `27`; metal avg `-0.2113` n `21`; unknown avg `1.819` n `1053`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3145`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1737`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1674`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1596`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1542`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.151`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1452`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1274`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1265`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
