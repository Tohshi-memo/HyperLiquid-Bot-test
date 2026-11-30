# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T08:22:25.300722+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.003` n `13`; crypto_alt avg `-0.2309` n `239`; crypto_major avg `-0.3548` n `8`; equity avg `-0.2086` n `168`; fx avg `-0.0006` n `6`; index avg `-0.0238` n `27`; metal avg `-0.0924` n `21`; unknown avg `0.1456` n `1229`
- 1h: commodity avg `-0.0414` n `13`; crypto_alt avg `-0.2471` n `239`; crypto_major avg `-0.4919` n `8`; equity avg `-0.2721` n `168`; fx avg `-0.046` n `6`; index avg `-0.0177` n `27`; metal avg `-0.1445` n `21`; unknown avg `0.0876` n `1205`
- 4h: commodity avg `-0.0381` n `13`; crypto_alt avg `0.0496` n `239`; crypto_major avg `-0.4738` n `8`; equity avg `0.1517` n `168`; fx avg `-0.0128` n `6`; index avg `0.0668` n `27`; metal avg `-0.1537` n `21`; unknown avg `42.7649` n `1187`
- 24h: commodity avg `0.1204` n `13`; crypto_alt avg `2.1526` n `239`; crypto_major avg `2.6864` n `8`; equity avg `2.4371` n `168`; fx avg `-0.1308` n `6`; index avg `0.3423` n `27`; metal avg `0.0056` n `20`; unknown avg `184.2453` n `936`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1447`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0637`, n `668`, weak_sample_signal
