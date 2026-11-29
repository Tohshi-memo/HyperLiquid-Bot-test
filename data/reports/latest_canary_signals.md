# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T01:52:24.235910+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0058` n `13`; crypto_alt avg `0.1549` n `239`; crypto_major avg `0.1158` n `8`; equity avg `0.0186` n `168`; fx avg `0.0006` n `6`; index avg `0.0007` n `27`; metal avg `0.0044` n `20`; unknown avg `0.507` n `1264`
- 1h: commodity avg `-0.0655` n `13`; crypto_alt avg `0.1612` n `239`; crypto_major avg `0.0739` n `8`; equity avg `0.0365` n `168`; fx avg `0.0037` n `6`; index avg `0.0022` n `27`; metal avg `-0.0015` n `20`; unknown avg `0.7457` n `1256`
- 4h: commodity avg `-0.0686` n `13`; crypto_alt avg `0.1222` n `239`; crypto_major avg `0.034` n `8`; equity avg `0.1257` n `168`; fx avg `-0.0027` n `6`; index avg `0.0148` n `27`; metal avg `0.0067` n `20`; unknown avg `3.9362` n `1226`
- 24h: commodity avg `0.1367` n `13`; crypto_alt avg `-3.7126` n `239`; crypto_major avg `-1.9052` n `8`; equity avg `-0.0253` n `168`; fx avg `0.0007` n `6`; index avg `-0.0245` n `27`; metal avg `0.025` n `20`; unknown avg `0.6806` n `1063`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.145`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1278`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1248`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0628`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0602`, n `668`, weak_sample_signal
