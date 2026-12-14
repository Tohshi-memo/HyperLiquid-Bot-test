# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T12:22:29.575096+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0124` n `13`; crypto_alt avg `0.0804` n `240`; crypto_major avg `0.3093` n `8`; equity avg `0.0068` n `169`; fx avg `-0.0087` n `6`; index avg `-0.0041` n `27`; metal avg `0.0569` n `21`; unknown avg `0.0076` n `1269`
- 1h: commodity avg `-0.1518` n `13`; crypto_alt avg `-0.2844` n `240`; crypto_major avg `0.0992` n `8`; equity avg `0.0015` n `169`; fx avg `-0.0287` n `6`; index avg `-0.0047` n `27`; metal avg `0.1316` n `21`; unknown avg `0.1956` n `1253`
- 4h: commodity avg `-0.1879` n `13`; crypto_alt avg `-0.6437` n `240`; crypto_major avg `-0.5186` n `8`; equity avg `-0.4652` n `169`; fx avg `0.0065` n `6`; index avg `-0.065` n `27`; metal avg `0.0884` n `21`; unknown avg `364.0691` n `1103`
- 24h: commodity avg `0.0319` n `13`; crypto_alt avg `-0.5256` n `240`; crypto_major avg `-0.4218` n `8`; equity avg `-0.7521` n `169`; fx avg `-0.0438` n `6`; index avg `-0.0655` n `27`; metal avg `-0.4681` n `21`; unknown avg `0.2049` n `1014`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1659`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
