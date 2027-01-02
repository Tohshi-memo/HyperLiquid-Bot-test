# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T15:52:28.925884+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.82` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0968` n `13`; crypto_alt avg `1.2756` n `240`; crypto_major avg `1.564` n `8`; equity avg `0.2328` n `212`; fx avg `0.0049` n `6`; index avg `0.0217` n `27`; metal avg `0.0892` n `21`; unknown avg `42.9231` n `1560`
- 1h: commodity avg `-0.0075` n `13`; crypto_alt avg `0.0933` n `240`; crypto_major avg `0.4395` n `8`; equity avg `-0.1259` n `212`; fx avg `0.0047` n `6`; index avg `-0.0199` n `27`; metal avg `0.0018` n `21`; unknown avg `29.8792` n `1534`
- 4h: commodity avg `0.2358` n `13`; crypto_alt avg `-0.1303` n `240`; crypto_major avg `-0.424` n `8`; equity avg `-0.4139` n `212`; fx avg `-0.0147` n `6`; index avg `-0.0563` n `27`; metal avg `-0.0475` n `21`; unknown avg `14.7592` n `1506`
- 24h: commodity avg `3.0921` n `13`; crypto_alt avg `-4.9479` n `240`; crypto_major avg `-4.2408` n `8`; equity avg `-2.5227` n `212`; fx avg `-0.0561` n `6`; index avg `-0.3446` n `27`; metal avg `-0.2019` n `21`; unknown avg `2.9657` n `1053`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3345`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.2049`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.2023`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1962`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1774`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1518`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1495`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.127`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
