# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T05:52:32.120025+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0026` n `13`; crypto_alt avg `0.17` n `240`; crypto_major avg `0.1438` n `8`; equity avg `0.0332` n `170`; fx avg `0.0002` n `6`; index avg `0.0004` n `27`; metal avg `0.0046` n `21`; unknown avg `1.8268` n `1286`
- 1h: commodity avg `0.0035` n `13`; crypto_alt avg `-0.0515` n `240`; crypto_major avg `-0.1664` n `8`; equity avg `0.0199` n `170`; fx avg `-0.0018` n `6`; index avg `0.0018` n `27`; metal avg `0.0048` n `21`; unknown avg `0.614` n `1268`
- 4h: commodity avg `-0.0099` n `13`; crypto_alt avg `-0.6243` n `240`; crypto_major avg `-0.9874` n `8`; equity avg `-0.1876` n `170`; fx avg `-0.0334` n `6`; index avg `-0.0089` n `27`; metal avg `-0.0271` n `21`; unknown avg `0.6329` n `1248`
- 24h: commodity avg `0.0405` n `13`; crypto_alt avg `-0.935` n `240`; crypto_major avg `-1.109` n `8`; equity avg `-0.3427` n `170`; fx avg `-0.0325` n `6`; index avg `-0.0271` n `27`; metal avg `-0.0439` n `21`; unknown avg `5.2206` n `924`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0569`, n `668`, weak_sample_signal
