# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T14:52:31.560632+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.84` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.1634` n `13`; crypto_alt avg `-0.0686` n `240`; crypto_major avg `-0.2425` n `8`; equity avg `-0.035` n `212`; fx avg `-0.0035` n `6`; index avg `-0.0175` n `27`; metal avg `-0.0141` n `21`; unknown avg `4.0871` n `1558`
- 1h: commodity avg `0.1361` n `13`; crypto_alt avg `-0.2424` n `240`; crypto_major avg `-0.6275` n `8`; equity avg `-0.2406` n `212`; fx avg `-0.0069` n `6`; index avg `-0.042` n `27`; metal avg `-0.0592` n `21`; unknown avg `3.6473` n `1530`
- 4h: commodity avg `0.4367` n `13`; crypto_alt avg `-0.2192` n `240`; crypto_major avg `-0.6544` n `8`; equity avg `-0.2195` n `212`; fx avg `-0.0139` n `6`; index avg `-0.0315` n `27`; metal avg `-0.0044` n `21`; unknown avg `11.7551` n `1502`
- 24h: commodity avg `3.0927` n `13`; crypto_alt avg `-4.9587` n `240`; crypto_major avg `-4.516` n `8`; equity avg `-2.3522` n `212`; fx avg `-0.054` n `6`; index avg `-0.3309` n `27`; metal avg `-0.1834` n `21`; unknown avg `1.784` n `1055`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3255`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.2004`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1949`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1863`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1722`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1457`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1451`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1111`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
