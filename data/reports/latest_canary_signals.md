# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T10:22:25.132566+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.82` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0599` n `13`; crypto_alt avg `0.17` n `240`; crypto_major avg `0.2899` n `8`; equity avg `0.1081` n `212`; fx avg `0.0016` n `6`; index avg `0.0137` n `27`; metal avg `0.0199` n `21`; unknown avg `0.7843` n `1547`
- 1h: commodity avg `0.4719` n `13`; crypto_alt avg `-0.1732` n `240`; crypto_major avg `0.1997` n `8`; equity avg `-0.0097` n `212`; fx avg `-0.0132` n `6`; index avg `-0.0129` n `27`; metal avg `0.0022` n `21`; unknown avg `0.3852` n `1521`
- 4h: commodity avg `0.7645` n `13`; crypto_alt avg `-0.4716` n `240`; crypto_major avg `0.0557` n `8`; equity avg `-0.5018` n `212`; fx avg `-0.0213` n `6`; index avg `-0.077` n `27`; metal avg `-0.0256` n `21`; unknown avg `3.6454` n `1359`
- 24h: commodity avg `2.551` n `13`; crypto_alt avg `-4.6533` n `240`; crypto_major avg `-4.1271` n `8`; equity avg `-2.2309` n `212`; fx avg `-0.0349` n `6`; index avg `-0.3265` n `27`; metal avg `-0.2073` n `21`; unknown avg `1.848` n `1057`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2947`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.16`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1538`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1519`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1514`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1495`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1368`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1347`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.127`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
