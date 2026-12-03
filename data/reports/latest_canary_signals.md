# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T02:37:44.342373+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0321` n `13`; crypto_alt avg `0.0754` n `240`; crypto_major avg `-0.0973` n `8`; equity avg `0.0173` n `168`; fx avg `-0.0111` n `6`; index avg `0.011` n `27`; metal avg `0.0292` n `21`; unknown avg `0.6508` n `1267`
- 1h: commodity avg `-0.096` n `13`; crypto_alt avg `0.0913` n `240`; crypto_major avg `-0.2756` n `8`; equity avg `0.1467` n `168`; fx avg `-0.0477` n `6`; index avg `0.0385` n `27`; metal avg `0.2829` n `21`; unknown avg `159.101` n `1257`
- 4h: commodity avg `-0.1589` n `13`; crypto_alt avg `-0.2743` n `240`; crypto_major avg `-0.5885` n `8`; equity avg `0.7212` n `168`; fx avg `-0.1377` n `6`; index avg `0.1202` n `27`; metal avg `0.1863` n `21`; unknown avg `429.3281` n `1193`
- 24h: commodity avg `-0.062` n `13`; crypto_alt avg `-0.0066` n `240`; crypto_major avg `-1.4178` n `8`; equity avg `1.4695` n `168`; fx avg `-0.1537` n `6`; index avg `0.0945` n `27`; metal avg `1.3097` n `21`; unknown avg `231.19` n `986`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0652`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0591`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0547`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0526`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0447`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0442`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0436`, n `668`, weak_sample_signal
