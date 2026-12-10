# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T18:52:28.963057+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `2.2501` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.0224` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.082` n `13`; crypto_alt avg `0.1432` n `240`; crypto_major avg `0.0379` n `8`; equity avg `0.1006` n `169`; fx avg `-0.0037` n `6`; index avg `0.0161` n `27`; metal avg `0.0047` n `21`; unknown avg `0.242` n `1272`
- 1h: commodity avg `0.1075` n `13`; crypto_alt avg `-0.1237` n `240`; crypto_major avg `-0.348` n `8`; equity avg `-0.7901` n `169`; fx avg `-0.026` n `6`; index avg `-0.0734` n `27`; metal avg `-0.094` n `21`; unknown avg `1.7714` n `1258`
- 4h: commodity avg `-0.1537` n `13`; crypto_alt avg `-0.9342` n `240`; crypto_major avg `-1.4678` n `8`; equity avg `-3.7179` n `169`; fx avg `-0.0075` n `6`; index avg `-0.4454` n `27`; metal avg `-0.5921` n `21`; unknown avg `3.8225` n `1246`
- 24h: commodity avg `0.2141` n `13`; crypto_alt avg `-0.763` n `240`; crypto_major avg `-3.4527` n `8`; equity avg `-2.9782` n `169`; fx avg `-0.1231` n `6`; index avg `-0.3734` n `27`; metal avg `-0.6943` n `21`; unknown avg `76.3526` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1406`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1269`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.063`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
