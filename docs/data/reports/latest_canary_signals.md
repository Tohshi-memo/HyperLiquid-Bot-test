# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T17:07:27.930887+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.9998` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.017` n `13`; crypto_alt avg `0.4991` n `240`; crypto_major avg `0.8208` n `8`; equity avg `0.0454` n `170`; fx avg `0.0022` n `6`; index avg `0.0103` n `27`; metal avg `0.0706` n `21`; unknown avg `0.2771` n `1260`
- 1h: commodity avg `0.1309` n `13`; crypto_alt avg `1.2039` n `240`; crypto_major avg `1.3574` n `8`; equity avg `0.503` n `170`; fx avg `0.0413` n `6`; index avg `0.0788` n `27`; metal avg `0.0556` n `21`; unknown avg `-0.2994` n `1258`
- 4h: commodity avg `-0.1318` n `13`; crypto_alt avg `1.8945` n `240`; crypto_major avg `1.858` n `8`; equity avg `1.8967` n `170`; fx avg `0.0257` n `6`; index avg `0.234` n `27`; metal avg `-0.1418` n `21`; unknown avg `-0.4435` n `1244`
- 24h: commodity avg `0.4364` n `13`; crypto_alt avg `6.737` n `240`; crypto_major avg `7.6912` n `8`; equity avg `6.7956` n `170`; fx avg `-0.1244` n `6`; index avg `0.623` n `27`; metal avg `0.9285` n `21`; unknown avg `8.0737` n `1098`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1812`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1736`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1671`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1475`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1391`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1224`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0631`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0576`, n `668`, weak_sample_signal
