# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T14:37:27.811156+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.84` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0723` n `13`; crypto_alt avg `0.2045` n `240`; crypto_major avg `0.2818` n `8`; equity avg `0.041` n `212`; fx avg `0.0008` n `6`; index avg `0.0056` n `27`; metal avg `0.014` n `21`; unknown avg `1.4434` n `1556`
- 1h: commodity avg `0.0267` n `13`; crypto_alt avg `-0.0996` n `240`; crypto_major avg `-0.5355` n `8`; equity avg `-0.3508` n `212`; fx avg `-0.0134` n `6`; index avg `-0.0485` n `27`; metal avg `-0.0567` n `21`; unknown avg `1.3249` n `1530`
- 4h: commodity avg `0.2399` n `13`; crypto_alt avg `-0.1219` n `240`; crypto_major avg `-0.4953` n `8`; equity avg `-0.2631` n `212`; fx avg `-0.0146` n `6`; index avg `-0.0185` n `27`; metal avg `0.014` n `21`; unknown avg `9.1403` n `1501`
- 24h: commodity avg `2.9303` n `13`; crypto_alt avg `-4.7488` n `240`; crypto_major avg `-4.1534` n `8`; equity avg `-2.2773` n `212`; fx avg `-0.0522` n `6`; index avg `-0.331` n `27`; metal avg `-0.1698` n `21`; unknown avg `1.0558` n `1057`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3231`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1981`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1922`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1834`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1708`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1452`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1431`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1042`, n `668`, weak_sample_signal
