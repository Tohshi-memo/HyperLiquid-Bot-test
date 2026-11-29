# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T07:07:24.857467+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0112` n `13`; crypto_alt avg `-0.1313` n `239`; crypto_major avg `-0.1144` n `8`; equity avg `-0.085` n `168`; fx avg `0.0132` n `6`; index avg `-0.0076` n `27`; metal avg `-0.0135` n `20`; unknown avg `0.3723` n `1252`
- 1h: commodity avg `-0.0266` n `13`; crypto_alt avg `-0.4029` n `239`; crypto_major avg `-0.3096` n `8`; equity avg `-0.1074` n `168`; fx avg `0.0109` n `6`; index avg `-0.0037` n `27`; metal avg `-0.03` n `20`; unknown avg `3.6819` n `1248`
- 4h: commodity avg `-0.0202` n `13`; crypto_alt avg `-0.5022` n `239`; crypto_major avg `0.0036` n `8`; equity avg `0.27` n `168`; fx avg `0.0003` n `6`; index avg `0.0394` n `27`; metal avg `-0.0091` n `20`; unknown avg `1.113` n `1214`
- 24h: commodity avg `0.0837` n `13`; crypto_alt avg `-2.1196` n `239`; crypto_major avg `-0.4677` n `8`; equity avg `0.7129` n `168`; fx avg `-0.0046` n `6`; index avg `0.0912` n `27`; metal avg `0.0369` n `20`; unknown avg `333.4011` n `1059`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1657`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1473`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1383`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0576`, n `668`, weak_sample_signal
