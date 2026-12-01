# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T05:52:27.383524+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.517` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0122` n `13`; crypto_alt avg `0.037` n `239`; crypto_major avg `0.0975` n `8`; equity avg `0.0757` n `168`; fx avg `-0.0083` n `6`; index avg `0.0117` n `27`; metal avg `0.0068` n `21`; unknown avg `1.4826` n `1267`
- 1h: commodity avg `0.0029` n `13`; crypto_alt avg `-0.1199` n `239`; crypto_major avg `-0.0205` n `8`; equity avg `-0.2488` n `168`; fx avg `-0.0077` n `6`; index avg `-0.023` n `27`; metal avg `-0.0562` n `21`; unknown avg `13.6127` n `1259`
- 4h: commodity avg `0.3625` n `13`; crypto_alt avg `1.4629` n `239`; crypto_major avg `1.8347` n `8`; equity avg `0.3598` n `168`; fx avg `-0.0062` n `6`; index avg `0.0484` n `27`; metal avg `0.3177` n `21`; unknown avg `6.8767` n `1239`
- 24h: commodity avg `-0.2956` n `13`; crypto_alt avg `2.3926` n `239`; crypto_major avg `1.7348` n `8`; equity avg `1.7382` n `168`; fx avg `-0.1189` n `6`; index avg `0.1741` n `27`; metal avg `-0.345` n `21`; unknown avg `53.4108` n `1043`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0496`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0486`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0475`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0441`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0428`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0383`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0376`, n `668`, weak_sample_signal
