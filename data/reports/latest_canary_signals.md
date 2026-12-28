# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T08:52:28.309918+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.72` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0052` n `13`; crypto_alt avg `0.1439` n `240`; crypto_major avg `0.1985` n `8`; equity avg `0.0684` n `206`; fx avg `-0.0063` n `6`; index avg `0.0121` n `27`; metal avg `0.0358` n `21`; unknown avg `0.7151` n `1378`
- 1h: commodity avg `-0.2324` n `13`; crypto_alt avg `0.2444` n `240`; crypto_major avg `0.3868` n `8`; equity avg `0.4597` n `206`; fx avg `0.0033` n `6`; index avg `0.0621` n `27`; metal avg `0.1392` n `21`; unknown avg `2.9506` n `1214`
- 4h: commodity avg `-0.1179` n `13`; crypto_alt avg `-0.9448` n `240`; crypto_major avg `-0.8774` n `8`; equity avg `-0.9133` n `206`; fx avg `0.0744` n `6`; index avg `-0.033` n `27`; metal avg `-0.1354` n `21`; unknown avg `1.884` n `1190`
- 24h: commodity avg `-0.4785` n `13`; crypto_alt avg `-3.8049` n `240`; crypto_major avg `-3.1339` n `8`; equity avg `-2.1674` n `206`; fx avg `0.0941` n `6`; index avg `-0.138` n `27`; metal avg `-0.368` n `21`; unknown avg `163.6964` n `1059`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1345`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1344`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1315`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.11`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
