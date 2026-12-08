# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T23:52:27.845041+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.11` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0116` n `13`; crypto_alt avg `-0.1137` n `240`; crypto_major avg `-0.376` n `8`; equity avg `-0.185` n `169`; fx avg `0.0013` n `6`; index avg `-0.0258` n `27`; metal avg `-0.0038` n `21`; unknown avg `4.3045` n `1274`
- 1h: commodity avg `-0.0685` n `13`; crypto_alt avg `-0.1533` n `240`; crypto_major avg `-0.3475` n `8`; equity avg `-0.6246` n `169`; fx avg `0.0051` n `6`; index avg `-0.0665` n `27`; metal avg `-0.0997` n `21`; unknown avg `-0.3458` n `1208`
- 4h: commodity avg `-0.0366` n `13`; crypto_alt avg `-0.4291` n `240`; crypto_major avg `-0.5227` n `8`; equity avg `-0.6379` n `169`; fx avg `-0.0142` n `6`; index avg `-0.068` n `27`; metal avg `-0.1415` n `21`; unknown avg `131.5618` n `1143`
- 24h: commodity avg `0.2676` n `13`; crypto_alt avg `0.6771` n `240`; crypto_major avg `0.139` n `8`; equity avg `0.3988` n `169`; fx avg `0.1297` n `6`; index avg `0.1271` n `27`; metal avg `-0.3266` n `21`; unknown avg `4.7127` n `1080`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1541`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
