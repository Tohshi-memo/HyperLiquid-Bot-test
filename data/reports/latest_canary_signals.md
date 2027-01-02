# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T10:12:36.682973+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.83` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.233` n `13`; crypto_alt avg `-0.1198` n `240`; crypto_major avg `0.0002` n `8`; equity avg `-0.0975` n `212`; fx avg `-0.0047` n `6`; index avg `-0.0245` n `27`; metal avg `-0.0138` n `21`; unknown avg `9.4488` n `1521`
- 1h: commodity avg `0.415` n `13`; crypto_alt avg `-0.2864` n `240`; crypto_major avg `-0.1121` n `8`; equity avg `-0.0783` n `212`; fx avg `-0.0131` n `6`; index avg `-0.017` n `27`; metal avg `-0.0069` n `21`; unknown avg `210.4888` n `1523`
- 4h: commodity avg `0.6993` n `13`; crypto_alt avg `-0.4392` n `240`; crypto_major avg `-0.1524` n `8`; equity avg `-0.6069` n `212`; fx avg `-0.0176` n `6`; index avg `-0.088` n `27`; metal avg `-0.0056` n `21`; unknown avg `4.1509` n `1359`
- 24h: commodity avg `2.4688` n `13`; crypto_alt avg `-4.6572` n `240`; crypto_major avg `-4.3551` n `8`; equity avg `-2.3278` n `212`; fx avg `-0.0405` n `6`; index avg `-0.3407` n `27`; metal avg `-0.2241` n `21`; unknown avg `1.8902` n `1057`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2821`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1523`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1522`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1499`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1464`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1325`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1277`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
