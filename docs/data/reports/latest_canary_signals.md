# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T16:52:27.705462+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0011` n `13`; crypto_alt avg `-0.1144` n `240`; crypto_major avg `-0.0749` n `8`; equity avg `0.0114` n `170`; fx avg `-0.0016` n `6`; index avg `-0.0023` n `27`; metal avg `-0.0024` n `21`; unknown avg `2.1179` n `1286`
- 1h: commodity avg `0.0078` n `13`; crypto_alt avg `-0.0868` n `240`; crypto_major avg `-0.1857` n `8`; equity avg `-0.0243` n `170`; fx avg `0.001` n `6`; index avg `-0.0026` n `27`; metal avg `-0.0097` n `21`; unknown avg `1.0315` n `1250`
- 4h: commodity avg `0.0428` n `13`; crypto_alt avg `-0.0492` n `240`; crypto_major avg `0.1134` n `8`; equity avg `0.0262` n `170`; fx avg `0.0164` n `6`; index avg `-0.005` n `27`; metal avg `-0.0153` n `21`; unknown avg `0.2444` n `1246`
- 24h: commodity avg `-0.0702` n `13`; crypto_alt avg `2.6487` n `240`; crypto_major avg `3.3226` n `8`; equity avg `1.2044` n `170`; fx avg `0.0411` n `6`; index avg `0.0185` n `27`; metal avg `0.1204` n `21`; unknown avg `25.5561` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0688`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
