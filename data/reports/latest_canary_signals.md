# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T14:22:37.239822+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0635` n `13`; crypto_alt avg `-0.2347` n `240`; crypto_major avg `-0.1944` n `8`; equity avg `0.0173` n `168`; fx avg `0.0085` n `6`; index avg `-0.0016` n `27`; metal avg `-0.0176` n `21`; unknown avg `0.3256` n `1267`
- 1h: commodity avg `0.0189` n `13`; crypto_alt avg `-0.1443` n `240`; crypto_major avg `-0.4895` n `8`; equity avg `0.089` n `168`; fx avg `-0.0072` n `6`; index avg `-0.0018` n `27`; metal avg `0.2335` n `21`; unknown avg `167.1594` n `1257`
- 4h: commodity avg `-0.1682` n `13`; crypto_alt avg `0.5148` n `240`; crypto_major avg `-0.1024` n `8`; equity avg `0.9559` n `168`; fx avg `-0.039` n `6`; index avg `0.0858` n `27`; metal avg `0.5121` n `21`; unknown avg `128.2106` n `1205`
- 24h: commodity avg `0.375` n `13`; crypto_alt avg `-0.2786` n `240`; crypto_major avg `-1.6007` n `8`; equity avg `0.2157` n `168`; fx avg `0.0322` n `6`; index avg `0.0623` n `27`; metal avg `0.4471` n `21`; unknown avg `4.8744` n `1100`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0756`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.063`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0602`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0532`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0514`, n `668`, weak_sample_signal
