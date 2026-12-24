# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T02:07:29.384542+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0284` n `13`; crypto_alt avg `0.0346` n `240`; crypto_major avg `0.0929` n `8`; equity avg `-0.2911` n `196`; fx avg `0.0128` n `6`; index avg `-0.0396` n `27`; metal avg `0.0097` n `21`; unknown avg `0.6712` n `1350`
- 1h: commodity avg `-0.0204` n `13`; crypto_alt avg `0.1872` n `240`; crypto_major avg `0.1339` n `8`; equity avg `-0.0005` n `196`; fx avg `0.0211` n `6`; index avg `0.007` n `27`; metal avg `0.1144` n `21`; unknown avg `-0.1407` n `1350`
- 4h: commodity avg `0.195` n `13`; crypto_alt avg `0.0555` n `240`; crypto_major avg `0.0995` n `8`; equity avg `-0.6477` n `196`; fx avg `0.0332` n `6`; index avg `-0.0924` n `27`; metal avg `-0.0105` n `21`; unknown avg `185.8647` n `1336`
- 24h: commodity avg `-0.6917` n `13`; crypto_alt avg `1.1526` n `240`; crypto_major avg `1.0652` n `8`; equity avg `1.7031` n `196`; fx avg `-0.0632` n `6`; index avg `0.1462` n `27`; metal avg `0.3167` n `21`; unknown avg `2.8212` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1376`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
