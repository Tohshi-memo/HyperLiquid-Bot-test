# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T05:52:34.220527+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.68` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0058` n `13`; crypto_alt avg `0.0505` n `240`; crypto_major avg `0.1092` n `8`; equity avg `-0.0198` n `206`; fx avg `0.0116` n `6`; index avg `0.0086` n `27`; metal avg `0.0427` n `21`; unknown avg `19.0624` n `1382`
- 1h: commodity avg `-0.0157` n `13`; crypto_alt avg `0.0411` n `240`; crypto_major avg `0.0035` n `8`; equity avg `-0.3513` n `206`; fx avg `0.0192` n `6`; index avg `-0.0229` n `27`; metal avg `-0.065` n `21`; unknown avg `4.8431` n `1350`
- 4h: commodity avg `0.0642` n `13`; crypto_alt avg `-0.3629` n `240`; crypto_major avg `-0.3793` n `8`; equity avg `-0.3898` n `206`; fx avg `-0.0177` n `6`; index avg `-0.0005` n `27`; metal avg `0.0008` n `21`; unknown avg `4.4368` n `1307`
- 24h: commodity avg `-0.37` n `13`; crypto_alt avg `-2.2194` n `240`; crypto_major avg `-1.4754` n `8`; equity avg `-1.4804` n `206`; fx avg `0.0399` n `6`; index avg `-0.1157` n `27`; metal avg `-0.2856` n `21`; unknown avg `413.0153` n `1097`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1374`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1335`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0758`, n `668`, weak_sample_signal
