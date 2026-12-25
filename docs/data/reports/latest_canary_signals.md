# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T01:15:18.570444+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.538` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0014` n `13`; crypto_alt avg `0.0361` n `240`; crypto_major avg `0.1525` n `8`; equity avg `-0.0199` n `198`; fx avg `0.0014` n `6`; index avg `0.0005` n `27`; metal avg `-0.0005` n `21`; unknown avg `0.9266` n `1366`
- 1h: commodity avg `-0.0111` n `13`; crypto_alt avg `-0.1192` n `240`; crypto_major avg `0.2588` n `8`; equity avg `0.0136` n `198`; fx avg `-0.0181` n `6`; index avg `0.0002` n `27`; metal avg `-0.0062` n `21`; unknown avg `0.3657` n `1348`
- 4h: commodity avg `-0.0037` n `13`; crypto_alt avg `0.9702` n `240`; crypto_major avg `1.5554` n `8`; equity avg `0.304` n `198`; fx avg `-0.0031` n `6`; index avg `0.0078` n `27`; metal avg `0.0174` n `21`; unknown avg `3.3375` n `1320`
- 24h: commodity avg `-0.5312` n `13`; crypto_alt avg `2.1617` n `240`; crypto_major avg `2.7696` n `8`; equity avg `0.8425` n `197`; fx avg `0.0675` n `6`; index avg `0.0198` n `27`; metal avg `0.3941` n `21`; unknown avg `0.9573` n `1091`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1332`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1233`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1109`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0623`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.058`, n `668`, weak_sample_signal
