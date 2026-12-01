# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T05:22:25.897044+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.6104` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.5077` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0007` n `13`; crypto_alt avg `-0.0765` n `239`; crypto_major avg `0.0977` n `8`; equity avg `-0.1243` n `168`; fx avg `-0.012` n `6`; index avg `-0.01` n `27`; metal avg `-0.0162` n `21`; unknown avg `-0.1946` n `1263`
- 1h: commodity avg `0.036` n `13`; crypto_alt avg `-0.0472` n `239`; crypto_major avg `0.1818` n `8`; equity avg `-0.0566` n `168`; fx avg `-0.0033` n `6`; index avg `0.0263` n `27`; metal avg `0.0504` n `21`; unknown avg `79.026` n `1257`
- 4h: commodity avg `0.3488` n `13`; crypto_alt avg `1.5624` n `239`; crypto_major avg `1.7574` n `8`; equity avg `0.147` n `168`; fx avg `0.0243` n `6`; index avg `0.0414` n `27`; metal avg `0.2497` n `21`; unknown avg `5.5373` n `1237`
- 24h: commodity avg `-0.2912` n `13`; crypto_alt avg `2.4617` n `239`; crypto_major avg `1.6241` n `8`; equity avg `1.8047` n `168`; fx avg `-0.1333` n `6`; index avg `0.2056` n `27`; metal avg `-0.3384` n `21`; unknown avg `53.2903` n `1041`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0514`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0485`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0451`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0443`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0397`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `-0.0392`, n `668`, weak_sample_signal
