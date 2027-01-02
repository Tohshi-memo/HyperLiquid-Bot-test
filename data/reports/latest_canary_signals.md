# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T19:52:30.378054+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.19` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.1075` n `13`; crypto_alt avg `-0.0441` n `240`; crypto_major avg `-0.0408` n `8`; equity avg `-0.0007` n `212`; fx avg `0.0034` n `6`; index avg `0.0014` n `27`; metal avg `0.0023` n `21`; unknown avg `8.4257` n `1552`
- 1h: commodity avg `0.2065` n `13`; crypto_alt avg `-0.3262` n `240`; crypto_major avg `-0.4215` n `8`; equity avg `-0.0188` n `212`; fx avg `0.0041` n `6`; index avg `0.0173` n `27`; metal avg `-0.0175` n `21`; unknown avg `12.3183` n `1530`
- 4h: commodity avg `-0.3708` n `13`; crypto_alt avg `0.5091` n `240`; crypto_major avg `0.2927` n `8`; equity avg `0.2905` n `212`; fx avg `0.0061` n `6`; index avg `0.0459` n `27`; metal avg `-0.0237` n `21`; unknown avg `15.5355` n `1438`
- 24h: commodity avg `2.4128` n `13`; crypto_alt avg `-4.508` n `240`; crypto_major avg `-4.2535` n `8`; equity avg `-2.19` n `212`; fx avg `-0.0538` n `6`; index avg `-0.3096` n `27`; metal avg `-0.2404` n `21`; unknown avg `159.6259` n `1037`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2287`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1732`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.151`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1412`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1397`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1267`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1251`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1175`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
