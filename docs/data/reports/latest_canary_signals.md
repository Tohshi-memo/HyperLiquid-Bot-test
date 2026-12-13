# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T16:37:28.330595+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0059` n `13`; crypto_alt avg `-0.1369` n `240`; crypto_major avg `-0.202` n `8`; equity avg `-0.0397` n `169`; fx avg `-0.0127` n `6`; index avg `0.0446` n `27`; metal avg `0.0005` n `21`; unknown avg `0.109` n `1279`
- 1h: commodity avg `-0.0328` n `13`; crypto_alt avg `-0.3118` n `240`; crypto_major avg `-0.4066` n `8`; equity avg `-0.1313` n `169`; fx avg `-0.0169` n `6`; index avg `0.0426` n `27`; metal avg `-0.0094` n `21`; unknown avg `-0.202` n `1243`
- 4h: commodity avg `0.0102` n `13`; crypto_alt avg `-0.2592` n `240`; crypto_major avg `-0.1545` n `8`; equity avg `-0.0887` n `169`; fx avg `-0.032` n `6`; index avg `0.0296` n `27`; metal avg `-0.0143` n `21`; unknown avg `0.0883` n `1237`
- 24h: commodity avg `0.0759` n `13`; crypto_alt avg `-0.0899` n `240`; crypto_major avg `-0.1291` n `8`; equity avg `0.0166` n `169`; fx avg `-0.0099` n `6`; index avg `0.0482` n `27`; metal avg `0.0085` n `21`; unknown avg `4.4144` n `1090`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1476`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1476`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1319`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
