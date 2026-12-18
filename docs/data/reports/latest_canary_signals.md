# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T12:37:35.920816+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.008` n `13`; crypto_alt avg `0.0511` n `240`; crypto_major avg `-0.0507` n `8`; equity avg `-0.1479` n `170`; fx avg `-0.0069` n `6`; index avg `-0.0145` n `27`; metal avg `0.016` n `21`; unknown avg `0.0731` n `1279`
- 1h: commodity avg `0.0064` n `13`; crypto_alt avg `0.293` n `240`; crypto_major avg `0.2038` n `8`; equity avg `0.2394` n `170`; fx avg `0.0124` n `6`; index avg `0.0206` n `27`; metal avg `0.0573` n `21`; unknown avg `0.7852` n `1249`
- 4h: commodity avg `-0.013` n `13`; crypto_alt avg `-0.1077` n `240`; crypto_major avg `0.4011` n `8`; equity avg `0.5528` n `170`; fx avg `0.0481` n `6`; index avg `0.0527` n `27`; metal avg `-0.0544` n `21`; unknown avg `0.2259` n `1235`
- 24h: commodity avg `-0.1716` n `13`; crypto_alt avg `0.4299` n `240`; crypto_major avg `-1.185` n `8`; equity avg `1.0904` n `170`; fx avg `0.05` n `6`; index avg `0.1854` n `27`; metal avg `-0.2692` n `21`; unknown avg `280.5992` n `1110`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1349`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1274`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
