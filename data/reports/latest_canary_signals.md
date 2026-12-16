# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T18:37:31.780136+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0485` n `13`; crypto_alt avg `-0.0172` n `240`; crypto_major avg `0.3222` n `8`; equity avg `0.3257` n `170`; fx avg `-0.0015` n `6`; index avg `0.0392` n `27`; metal avg `0.0252` n `21`; unknown avg `0.0324` n `1280`
- 1h: commodity avg `0.0778` n `13`; crypto_alt avg `0.3722` n `240`; crypto_major avg `0.2553` n `8`; equity avg `0.3239` n `170`; fx avg `-0.0102` n `6`; index avg `0.0513` n `27`; metal avg `-0.0372` n `21`; unknown avg `0.9833` n `1266`
- 4h: commodity avg `0.1796` n `13`; crypto_alt avg `-1.0601` n `240`; crypto_major avg `-0.7301` n `8`; equity avg `-0.5292` n `170`; fx avg `-0.0392` n `6`; index avg `0.0394` n `27`; metal avg `-0.1939` n `21`; unknown avg `-0.5833` n `1252`
- 24h: commodity avg `1.0089` n `13`; crypto_alt avg `-1.702` n `240`; crypto_major avg `-3.765` n `8`; equity avg `0.8162` n `170`; fx avg `-0.0628` n `6`; index avg `0.1032` n `27`; metal avg `-0.7779` n `21`; unknown avg `2.178` n `1147`

## Correlations

- flow_alert_score -> metal_forward_1h_return_pct: corr `0.286`, n `668`, moderate_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.2787`, n `668`, moderate_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1391`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1291`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1283`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
