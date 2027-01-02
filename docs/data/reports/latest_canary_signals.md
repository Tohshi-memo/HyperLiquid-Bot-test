# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T21:36:17.584320+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.57` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0273` n `13`; crypto_alt avg `0.0404` n `240`; crypto_major avg `0.0156` n `8`; equity avg `-0.0059` n `212`; fx avg `-0.002` n `6`; index avg `-0.0016` n `27`; metal avg `0.002` n `21`; unknown avg `0.4392` n `1550`
- 1h: commodity avg `-0.0392` n `13`; crypto_alt avg `-0.1564` n `240`; crypto_major avg `-0.0593` n `8`; equity avg `-0.0193` n `212`; fx avg `-0.0078` n `6`; index avg `-0.0155` n `27`; metal avg `0.0046` n `21`; unknown avg `-0.1741` n `1356`
- 4h: commodity avg `0.192` n `13`; crypto_alt avg `0.1094` n `240`; crypto_major avg `0.4079` n `8`; equity avg `0.1681` n `212`; fx avg `-0.0044` n `6`; index avg `0.0242` n `27`; metal avg `-0.0081` n `21`; unknown avg `0.2157` n `1258`
- 24h: commodity avg `2.0059` n `13`; crypto_alt avg `-3.0956` n `240`; crypto_major avg `-2.1921` n `8`; equity avg `-1.7632` n `212`; fx avg `-0.0616` n `6`; index avg `-0.2617` n `27`; metal avg `-0.1841` n `21`; unknown avg `154.5243` n `1057`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2171`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1718`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1495`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1398`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.138`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.131`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1239`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0984`, n `668`, weak_sample_signal
