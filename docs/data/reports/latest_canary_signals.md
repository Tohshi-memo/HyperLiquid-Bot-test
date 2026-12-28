# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T20:07:59.073908+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.8` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0632` n `13`; crypto_alt avg `0.1346` n `240`; crypto_major avg `0.2168` n `8`; equity avg `0.004` n `206`; fx avg `0.0048` n `6`; index avg `-0.0025` n `27`; metal avg `-0.0056` n `21`; unknown avg `0.168` n `1326`
- 1h: commodity avg `0.0217` n `13`; crypto_alt avg `0.0952` n `240`; crypto_major avg `0.4475` n `8`; equity avg `0.2156` n `206`; fx avg `0.0121` n `6`; index avg `0.0212` n `27`; metal avg `0.016` n `21`; unknown avg `0.5508` n `1330`
- 4h: commodity avg `0.1251` n `13`; crypto_alt avg `0.0957` n `240`; crypto_major avg `0.4003` n `8`; equity avg `0.7776` n `206`; fx avg `0.0108` n `6`; index avg `0.0754` n `27`; metal avg `-0.0079` n `21`; unknown avg `124.1866` n `1324`
- 24h: commodity avg `-0.7617` n `13`; crypto_alt avg `-3.451` n `240`; crypto_major avg `-2.7267` n `8`; equity avg `-1.1344` n `206`; fx avg `0.063` n `6`; index avg `-0.0475` n `27`; metal avg `-0.5186` n `21`; unknown avg `248.3683` n `993`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1229`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
