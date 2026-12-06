# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T08:52:27.766187+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0082` n `13`; crypto_alt avg `0.1796` n `240`; crypto_major avg `0.2072` n `8`; equity avg `0.0073` n `169`; fx avg `0.0064` n `6`; index avg `-0.0024` n `27`; metal avg `-0.0062` n `21`; unknown avg `0.0086` n `1269`
- 1h: commodity avg `0.0137` n `13`; crypto_alt avg `0.3185` n `240`; crypto_major avg `-0.0968` n `8`; equity avg `-0.0084` n `169`; fx avg `0.0009` n `6`; index avg `-0.0041` n `27`; metal avg `-0.0007` n `21`; unknown avg `125.7534` n `1213`
- 4h: commodity avg `-0.0088` n `13`; crypto_alt avg `0.8885` n `240`; crypto_major avg `0.0122` n `8`; equity avg `0.0275` n `169`; fx avg `0.0084` n `6`; index avg `-0.0167` n `27`; metal avg `0.0066` n `21`; unknown avg `-0.1662` n `1187`
- 24h: commodity avg `0.0412` n `13`; crypto_alt avg `0.1704` n `240`; crypto_major avg `-0.3439` n `8`; equity avg `-0.192` n `169`; fx avg `0.0738` n `6`; index avg `-0.1011` n `27`; metal avg `-0.0015` n `21`; unknown avg `251.7711` n `1039`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1374`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
