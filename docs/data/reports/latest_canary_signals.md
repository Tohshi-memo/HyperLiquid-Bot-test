# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T02:22:30.954615+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.1494` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_metal_divergence: score `1.5663` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0554` n `13`; crypto_alt avg `1.022` n `239`; crypto_major avg `1.182` n `8`; equity avg `0.3203` n `168`; fx avg `0.0118` n `6`; index avg `0.0331` n `27`; metal avg `0.0664` n `21`; unknown avg `0.4489` n `1259`
- 1h: commodity avg `0.0698` n `13`; crypto_alt avg `1.5453` n `239`; crypto_major avg `1.5694` n `8`; equity avg `0.6085` n `168`; fx avg `0.0292` n `6`; index avg `0.0685` n `27`; metal avg `0.0031` n `21`; unknown avg `1.7075` n `1259`
- 4h: commodity avg `0.1248` n `13`; crypto_alt avg `1.8711` n `239`; crypto_major avg `2.0214` n `8`; equity avg `0.908` n `168`; fx avg `0.0254` n `6`; index avg `0.1474` n `27`; metal avg `-0.128` n `21`; unknown avg `1.8797` n `1219`
- 24h: commodity avg `-0.3595` n `13`; crypto_alt avg `2.9801` n `239`; crypto_major avg `2.2859` n `8`; equity avg `3.4165` n `168`; fx avg `-0.2014` n `6`; index avg `0.3533` n `27`; metal avg `-0.6029` n `21`; unknown avg `6.8007` n `1055`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0685`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0546`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0542`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.05`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0484`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0397`, n `668`, weak_sample_signal
