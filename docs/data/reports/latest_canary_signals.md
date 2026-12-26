# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T00:22:29.153114+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0031` n `13`; crypto_alt avg `-0.0422` n `240`; crypto_major avg `-0.2282` n `8`; equity avg `-0.0179` n `198`; fx avg `0.0008` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0166` n `21`; unknown avg `0.4696` n `1362`
- 1h: commodity avg `0.0103` n `13`; crypto_alt avg `0.1891` n `240`; crypto_major avg `-0.2811` n `8`; equity avg `-0.0007` n `198`; fx avg `0.0024` n `6`; index avg `-0.001` n `27`; metal avg `-0.0528` n `21`; unknown avg `0.5628` n `1328`
- 4h: commodity avg `-0.0196` n `13`; crypto_alt avg `0.7548` n `240`; crypto_major avg `0.4817` n `8`; equity avg `0.0939` n `198`; fx avg `0.0385` n `6`; index avg `0.0106` n `27`; metal avg `-0.0485` n `21`; unknown avg `150.064` n `1142`
- 24h: commodity avg `0.0675` n `13`; crypto_alt avg `0.1436` n `240`; crypto_major avg `0.3875` n `8`; equity avg `-0.3405` n `198`; fx avg `-0.0113` n `6`; index avg `-0.0425` n `27`; metal avg `0.0258` n `21`; unknown avg `160.6554` n `1076`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0755`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
