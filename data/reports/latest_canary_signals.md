# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T17:37:29.484519+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.8574` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.8341` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0577` n `13`; crypto_alt avg `0.3497` n `240`; crypto_major avg `0.4092` n `8`; equity avg `-0.0367` n `170`; fx avg `-0.0153` n `6`; index avg `-0.0083` n `27`; metal avg `0.0469` n `21`; unknown avg `1.6458` n `1279`
- 1h: commodity avg `0.0915` n `13`; crypto_alt avg `0.4354` n `240`; crypto_major avg `-0.0115` n `8`; equity avg `0.3378` n `170`; fx avg `-0.0128` n `6`; index avg `0.0201` n `27`; metal avg `0.0101` n `21`; unknown avg `0.978` n `1261`
- 4h: commodity avg `0.1532` n `13`; crypto_alt avg `2.2649` n `240`; crypto_major avg `3.0106` n `8`; equity avg `2.1632` n `170`; fx avg `-0.0994` n `6`; index avg `0.2131` n `27`; metal avg `0.1765` n `21`; unknown avg `31.5521` n `1245`
- 24h: commodity avg `0.1603` n `13`; crypto_alt avg `-0.0495` n `240`; crypto_major avg `-1.0688` n `8`; equity avg `0.918` n `170`; fx avg `-0.0372` n `6`; index avg `0.1141` n `27`; metal avg `-0.2893` n `21`; unknown avg `280.2357` n `1110`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
