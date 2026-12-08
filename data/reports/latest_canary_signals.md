# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T10:37:26.925338+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0306` n `13`; crypto_alt avg `0.036` n `240`; crypto_major avg `-0.0073` n `8`; equity avg `-0.0374` n `169`; fx avg `0.0095` n `6`; index avg `-0.0093` n `27`; metal avg `-0.0023` n `21`; unknown avg `0.1907` n `1272`
- 1h: commodity avg `0.0799` n `13`; crypto_alt avg `-0.1904` n `240`; crypto_major avg `-0.3364` n `8`; equity avg `-0.4368` n `169`; fx avg `0.0266` n `6`; index avg `-0.0535` n `27`; metal avg `-0.079` n `21`; unknown avg `0.7106` n `1256`
- 4h: commodity avg `0.3114` n `13`; crypto_alt avg `0.3705` n `240`; crypto_major avg `-0.2068` n `8`; equity avg `-0.5907` n `169`; fx avg `0.0044` n `6`; index avg `-0.0385` n `27`; metal avg `-0.141` n `21`; unknown avg `2.3555` n `1200`
- 24h: commodity avg `-0.5721` n `13`; crypto_alt avg `1.3481` n `240`; crypto_major avg `-1.926` n `8`; equity avg `3.0752` n `169`; fx avg `0.1226` n `6`; index avg `0.0252` n `27`; metal avg `-0.1456` n `21`; unknown avg `11.0109` n `1132`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1216`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1057`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1002`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
