# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T01:07:44.226597+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1` n `13`; crypto_alt avg `-0.0087` n `240`; crypto_major avg `0.127` n `8`; equity avg `0.1763` n `168`; fx avg `0.0117` n `6`; index avg `0.0139` n `27`; metal avg `-0.0548` n `21`; unknown avg `9.0381` n `1252`
- 1h: commodity avg `0.1059` n `13`; crypto_alt avg `-0.0688` n `240`; crypto_major avg `-0.1232` n `8`; equity avg `0.3246` n `168`; fx avg `0.013` n `6`; index avg `0.0562` n `27`; metal avg `-0.1672` n `21`; unknown avg `7.5274` n `1258`
- 4h: commodity avg `0.0774` n `13`; crypto_alt avg `-1.178` n `240`; crypto_major avg `-0.7645` n `8`; equity avg `-0.2115` n `168`; fx avg `-0.005` n `6`; index avg `0.0683` n `27`; metal avg `-0.2729` n `21`; unknown avg `4.6717` n `1218`
- 24h: commodity avg `1.324` n `13`; crypto_alt avg `0.1887` n `240`; crypto_major avg `0.371` n `8`; equity avg `1.9546` n `168`; fx avg `0.0877` n `6`; index avg `0.2712` n `27`; metal avg `-0.1834` n `21`; unknown avg `8.0756` n `1098`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0563`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `0.0526`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0525`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0519`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0514`, n `668`, weak_sample_signal
