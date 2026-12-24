# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T02:22:36.998668+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0182` n `13`; crypto_alt avg `0.0368` n `240`; crypto_major avg `0.0946` n `8`; equity avg `0.1725` n `196`; fx avg `-0.0005` n `6`; index avg `0.0172` n `27`; metal avg `0.0517` n `21`; unknown avg `1.5725` n `1370`
- 1h: commodity avg `-0.0293` n `13`; crypto_alt avg `0.1302` n `240`; crypto_major avg `0.1539` n `8`; equity avg `-0.014` n `196`; fx avg `0.0334` n `6`; index avg `0.0012` n `27`; metal avg `0.1853` n `21`; unknown avg `1.3749` n `1352`
- 4h: commodity avg `-0.1342` n `13`; crypto_alt avg `0.0182` n `240`; crypto_major avg `0.1255` n `8`; equity avg `-0.4437` n `196`; fx avg `0.024` n `6`; index avg `-0.0839` n `27`; metal avg `0.0501` n `21`; unknown avg `188.4317` n `1338`
- 24h: commodity avg `-0.677` n `13`; crypto_alt avg `1.2756` n `240`; crypto_major avg `1.2331` n `8`; equity avg `2.0372` n `196`; fx avg `-0.0555` n `6`; index avg `0.1839` n `27`; metal avg `0.345` n `21`; unknown avg `5.4243` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1363`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
