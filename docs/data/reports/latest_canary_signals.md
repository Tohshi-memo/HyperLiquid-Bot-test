# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T18:52:35.147281+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.6284` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0403` n `13`; crypto_alt avg `0.016` n `240`; crypto_major avg `0.0582` n `8`; equity avg `0.0707` n `170`; fx avg `-0.0092` n `6`; index avg `0.0089` n `27`; metal avg `0.0032` n `21`; unknown avg `1.8292` n `1281`
- 1h: commodity avg `-0.0459` n `13`; crypto_alt avg `0.2588` n `240`; crypto_major avg `0.3557` n `8`; equity avg `0.3842` n `170`; fx avg `-0.0109` n `6`; index avg `0.0431` n `27`; metal avg `0.0548` n `21`; unknown avg `1.5776` n `1259`
- 4h: commodity avg `0.0921` n `13`; crypto_alt avg `1.3605` n `240`; crypto_major avg `1.9065` n `8`; equity avg `0.8278` n `170`; fx avg `-0.0512` n `6`; index avg `0.1336` n `27`; metal avg `0.2781` n `21`; unknown avg `30.0224` n `1247`
- 24h: commodity avg `0.1813` n `13`; crypto_alt avg `0.2821` n `240`; crypto_major avg `-0.1847` n `8`; equity avg `0.8084` n `170`; fx avg `-0.0303` n `6`; index avg `0.0923` n `27`; metal avg `-0.2314` n `21`; unknown avg `-1.4719` n `1111`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
