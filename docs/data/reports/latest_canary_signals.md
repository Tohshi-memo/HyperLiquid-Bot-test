# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T22:52:24.093284+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0147` n `13`; crypto_alt avg `0.0919` n `240`; crypto_major avg `0.1301` n `8`; equity avg `0.0833` n `169`; fx avg `0.001` n `6`; index avg `0.0104` n `27`; metal avg `0.0058` n `21`; unknown avg `0.1033` n `1271`
- 1h: commodity avg `-0.067` n `13`; crypto_alt avg `-0.1618` n `240`; crypto_major avg `-0.0543` n `8`; equity avg `-0.0047` n `169`; fx avg `0.0164` n `6`; index avg `0.0034` n `27`; metal avg `0.0057` n `21`; unknown avg `-0.0845` n `1235`
- 4h: commodity avg `-0.0062` n `13`; crypto_alt avg `-0.4605` n `240`; crypto_major avg `-0.1623` n `8`; equity avg `0.0154` n `169`; fx avg `0.0297` n `6`; index avg `0.0119` n `27`; metal avg `-0.0135` n `21`; unknown avg `-0.1263` n `1181`
- 24h: commodity avg `-0.049` n `13`; crypto_alt avg `-0.1243` n `240`; crypto_major avg `0.4889` n `8`; equity avg `0.1572` n `169`; fx avg `0.0372` n `6`; index avg `0.0295` n `27`; metal avg `0.0041` n `21`; unknown avg `1.1291` n `1056`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1495`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1446`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1358`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1033`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.1018`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
