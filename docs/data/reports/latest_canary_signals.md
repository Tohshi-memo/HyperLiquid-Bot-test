# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T17:07:55.244775+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.05` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0144` n `13`; crypto_alt avg `-0.1399` n `240`; crypto_major avg `-0.1283` n `8`; equity avg `-0.0028` n `196`; fx avg `-0.0073` n `6`; index avg `0.01` n `27`; metal avg `0.0524` n `21`; unknown avg `0.2239` n `1346`
- 1h: commodity avg `0.0281` n `13`; crypto_alt avg `-0.0689` n `240`; crypto_major avg `0.2264` n `8`; equity avg `0.1849` n `196`; fx avg `-0.0018` n `6`; index avg `0.0179` n `27`; metal avg `0.1947` n `21`; unknown avg `0.5379` n `1342`
- 4h: commodity avg `-0.011` n `13`; crypto_alt avg `-0.5806` n `240`; crypto_major avg `-0.6312` n `8`; equity avg `0.2582` n `196`; fx avg `-0.0172` n `6`; index avg `0.0059` n `27`; metal avg `0.0645` n `21`; unknown avg `95.1255` n `1328`
- 24h: commodity avg `-0.7341` n `13`; crypto_alt avg `2.3065` n `240`; crypto_major avg `2.5606` n `8`; equity avg `1.1803` n `194`; fx avg `-0.0627` n `6`; index avg `0.1352` n `27`; metal avg `0.2139` n `21`; unknown avg `3.5569` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1422`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
