# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T00:37:31.892562+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0009` n `13`; crypto_alt avg `-0.1426` n `240`; crypto_major avg `-0.1335` n `8`; equity avg `-0.0085` n `206`; fx avg `0.0005` n `6`; index avg `-0.0003` n `27`; metal avg `0.002` n `21`; unknown avg `0.0749` n `1369`
- 1h: commodity avg `0.0163` n `13`; crypto_alt avg `-0.2079` n `240`; crypto_major avg `0.0154` n `8`; equity avg `0.0137` n `206`; fx avg `-0.0286` n `6`; index avg `0.0011` n `27`; metal avg `0.0016` n `21`; unknown avg `0.3572` n `1331`
- 4h: commodity avg `-0.0633` n `13`; crypto_alt avg `-0.3797` n `240`; crypto_major avg `-0.2942` n `8`; equity avg `0.0511` n `206`; fx avg `-0.0197` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0041` n `21`; unknown avg `-0.0332` n `1237`
- 24h: commodity avg `-0.1021` n `13`; crypto_alt avg `-1.3634` n `240`; crypto_major avg `-1.138` n `8`; equity avg `0.3773` n `203`; fx avg `-0.0094` n `6`; index avg `-0.0146` n `27`; metal avg `0.0201` n `21`; unknown avg `101.6626` n `1079`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
