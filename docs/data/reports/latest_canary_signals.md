# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T23:37:29.211551+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0509` n `13`; crypto_alt avg `0.0186` n `240`; crypto_major avg `0.0839` n `8`; equity avg `-0.0173` n `206`; fx avg `0.0028` n `6`; index avg `0.0006` n `27`; metal avg `-0.0006` n `21`; unknown avg `0.0163` n `1373`
- 1h: commodity avg `-0.0541` n `13`; crypto_alt avg `0.3528` n `240`; crypto_major avg `0.4167` n `8`; equity avg `0.099` n `206`; fx avg `-0.0` n `6`; index avg `0.0026` n `27`; metal avg `0.0042` n `21`; unknown avg `-0.1365` n `1353`
- 4h: commodity avg `-0.0542` n `13`; crypto_alt avg `-0.0579` n `240`; crypto_major avg `-0.2914` n `8`; equity avg `0.3012` n `206`; fx avg `-0.0005` n `6`; index avg `0.0011` n `27`; metal avg `0.0013` n `21`; unknown avg `0.2628` n `1237`
- 24h: commodity avg `-0.1047` n `13`; crypto_alt avg `-0.9216` n `240`; crypto_major avg `-1.2199` n `8`; equity avg `0.1775` n `203`; fx avg `0.0224` n `6`; index avg `-0.0152` n `27`; metal avg `-0.0379` n `21`; unknown avg `101.7122` n `1079`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1149`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
