# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T05:22:24.682583+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.0` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.7096` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_metal_divergence: score `1.5773` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0187` n `13`; crypto_alt avg `0.4208` n `240`; crypto_major avg `0.4597` n `8`; equity avg `0.0686` n `169`; fx avg `0.0044` n `6`; index avg `0.0064` n `27`; metal avg `0.0003` n `21`; unknown avg `11.1185` n `1268`
- 1h: commodity avg `0.0419` n `13`; crypto_alt avg `1.3754` n `240`; crypto_major avg `1.5605` n `8`; equity avg `0.1428` n `169`; fx avg `-0.0101` n `6`; index avg `0.0031` n `27`; metal avg `-0.0168` n `21`; unknown avg `9.3862` n `1256`
- 4h: commodity avg `0.0035` n `13`; crypto_alt avg `2.7844` n `240`; crypto_major avg `1.7345` n `8`; equity avg `0.9877` n `169`; fx avg `0.0086` n `6`; index avg `0.0935` n `27`; metal avg `0.0249` n `21`; unknown avg `8.8145` n `1244`
- 24h: commodity avg `-0.681` n `13`; crypto_alt avg `-10.1725` n `240`; crypto_major avg `-10.1632` n `8`; equity avg `-1.041` n `169`; fx avg `0.0494` n `6`; index avg `-0.1398` n `27`; metal avg `0.9222` n `21`; unknown avg `-1.0823` n `1013`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1113`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0993`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
