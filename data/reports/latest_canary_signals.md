# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T06:07:29.441915+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0557` n `13`; crypto_alt avg `-0.0682` n `240`; crypto_major avg `-0.1305` n `8`; equity avg `-0.0901` n `196`; fx avg `0.0124` n `6`; index avg `-0.0075` n `27`; metal avg `0.0578` n `21`; unknown avg `-0.107` n `1324`
- 1h: commodity avg `-0.0572` n `13`; crypto_alt avg `0.7153` n `240`; crypto_major avg `0.6292` n `8`; equity avg `0.2414` n `196`; fx avg `0.0121` n `6`; index avg `0.0351` n `27`; metal avg `0.0903` n `21`; unknown avg `3.7689` n `1320`
- 4h: commodity avg `-0.1366` n `13`; crypto_alt avg `0.3287` n `240`; crypto_major avg `0.8043` n `8`; equity avg `0.373` n `196`; fx avg `-0.002` n `6`; index avg `0.0329` n `27`; metal avg `0.2992` n `21`; unknown avg `2.5925` n `1296`
- 24h: commodity avg `-0.8083` n `13`; crypto_alt avg `1.8078` n `240`; crypto_major avg `1.9239` n `8`; equity avg `2.2031` n `196`; fx avg `-0.0077` n `6`; index avg `0.1837` n `27`; metal avg `0.8946` n `21`; unknown avg `5.3813` n `1076`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1261`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1206`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
