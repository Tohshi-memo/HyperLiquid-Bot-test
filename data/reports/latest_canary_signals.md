# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T12:07:26.343615+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1254` n `13`; crypto_alt avg `0.3543` n `240`; crypto_major avg `0.0805` n `8`; equity avg `0.1439` n `169`; fx avg `-0.0097` n `6`; index avg `0.0206` n `27`; metal avg `0.0345` n `21`; unknown avg `0.0893` n `1235`
- 1h: commodity avg `-0.231` n `13`; crypto_alt avg `0.0304` n `240`; crypto_major avg `0.2413` n `8`; equity avg `0.1601` n `169`; fx avg `0.019` n `6`; index avg `0.0321` n `27`; metal avg `0.0962` n `21`; unknown avg `41.8724` n `1227`
- 4h: commodity avg `-0.4396` n `13`; crypto_alt avg `0.0613` n `240`; crypto_major avg `-0.0437` n `8`; equity avg `0.9632` n `169`; fx avg `-0.0419` n `6`; index avg `0.1099` n `27`; metal avg `0.268` n `21`; unknown avg `0.1093` n `1163`
- 24h: commodity avg `-0.6938` n `13`; crypto_alt avg `0.5515` n `240`; crypto_major avg `1.1181` n `8`; equity avg `0.1026` n `169`; fx avg `-0.029` n `6`; index avg `-0.1013` n `27`; metal avg `-0.6976` n `21`; unknown avg `161.3038` n `1086`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0679`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0612`, n `668`, weak_sample_signal
