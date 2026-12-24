# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T08:37:33.083736+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.6062` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0586` n `13`; crypto_alt avg `0.3383` n `240`; crypto_major avg `0.3701` n `8`; equity avg `0.0458` n `196`; fx avg `-0.0189` n `6`; index avg `-0.0151` n `27`; metal avg `-0.0114` n `21`; unknown avg `1.004` n `1364`
- 1h: commodity avg `-0.1573` n `13`; crypto_alt avg `0.6621` n `240`; crypto_major avg `0.8017` n `8`; equity avg `0.1464` n `196`; fx avg `-0.008` n `6`; index avg `-0.0107` n `27`; metal avg `0.0229` n `21`; unknown avg `7.4543` n `1310`
- 4h: commodity avg `-0.1654` n `13`; crypto_alt avg `1.7365` n `240`; crypto_major avg `1.7879` n `8`; equity avg `0.3524` n `196`; fx avg `-0.0005` n `6`; index avg `-0.0041` n `27`; metal avg `0.1817` n `21`; unknown avg `10.8785` n `1258`
- 24h: commodity avg `-0.712` n `13`; crypto_alt avg `2.113` n `240`; crypto_major avg `2.4526` n `8`; equity avg `1.9822` n `196`; fx avg `-0.0264` n `6`; index avg `0.1249` n `27`; metal avg `0.803` n `21`; unknown avg `27.3178` n `1074`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1213`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0878`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
