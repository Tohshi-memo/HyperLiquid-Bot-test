# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T01:37:24.850886+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0104` n `13`; crypto_alt avg `-0.0265` n `239`; crypto_major avg `-0.046` n `8`; equity avg `0.0232` n `168`; fx avg `-0.0013` n `6`; index avg `0.003` n `27`; metal avg `0.0034` n `20`; unknown avg `1.3203` n `1272`
- 1h: commodity avg `-0.1692` n `13`; crypto_alt avg `-0.0734` n `239`; crypto_major avg `-0.0794` n `8`; equity avg `0.0418` n `168`; fx avg `-0.0043` n `6`; index avg `0.0005` n `27`; metal avg `-0.0051` n `20`; unknown avg `1.1153` n `1260`
- 4h: commodity avg `0.0303` n `13`; crypto_alt avg `-0.0021` n `239`; crypto_major avg `-0.0067` n `8`; equity avg `0.1186` n `168`; fx avg `0.0062` n `6`; index avg `0.0162` n `27`; metal avg `0.0039` n `20`; unknown avg `1.6265` n `1220`
- 24h: commodity avg `0.1254` n `13`; crypto_alt avg `-3.8113` n `239`; crypto_major avg `-1.8823` n `8`; equity avg `-0.0439` n `168`; fx avg `-0.002` n `6`; index avg `-0.0239` n `27`; metal avg `0.0234` n `20`; unknown avg `0.7319` n `1065`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1601`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1438`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1236`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
