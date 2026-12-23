# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T17:23:00.413400+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0363` n `13`; crypto_alt avg `0.1198` n `240`; crypto_major avg `0.1653` n `8`; equity avg `0.0186` n `196`; fx avg `-0.0101` n `6`; index avg `0.0119` n `27`; metal avg `0.0804` n `21`; unknown avg `0.1948` n `1366`
- 1h: commodity avg `-0.009` n `13`; crypto_alt avg `0.0469` n `240`; crypto_major avg `0.2841` n `8`; equity avg `0.0772` n `196`; fx avg `-0.0224` n `6`; index avg `0.0173` n `27`; metal avg `0.2311` n `21`; unknown avg `0.445` n `1340`
- 4h: commodity avg `-0.1028` n `13`; crypto_alt avg `-0.2481` n `240`; crypto_major avg `-0.1834` n `8`; equity avg `0.4321` n `196`; fx avg `-0.0295` n `6`; index avg `0.0388` n `27`; metal avg `0.1529` n `21`; unknown avg `95.3591` n `1326`
- 24h: commodity avg `-0.7413` n `13`; crypto_alt avg `2.5926` n `240`; crypto_major avg `2.9937` n `8`; equity avg `1.2583` n `194`; fx avg `-0.0721` n `6`; index avg `0.1545` n `27`; metal avg `0.3519` n `21`; unknown avg `4.6404` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1422`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.06`, n `668`, weak_sample_signal
