# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T22:37:28.877310+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0046` n `13`; crypto_alt avg `-0.2783` n `240`; crypto_major avg `-0.2968` n `8`; equity avg `-0.0406` n `198`; fx avg `0.0` n `6`; index avg `-0.0028` n `27`; metal avg `-0.0085` n `21`; unknown avg `1.5053` n `1368`
- 1h: commodity avg `0.0239` n `13`; crypto_alt avg `-0.016` n `240`; crypto_major avg `0.2071` n `8`; equity avg `0.0037` n `198`; fx avg `-0.0013` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0031` n `21`; unknown avg `0.4796` n `1344`
- 4h: commodity avg `0.1098` n `13`; crypto_alt avg `0.4173` n `240`; crypto_major avg `0.67` n `8`; equity avg `0.0451` n `198`; fx avg `0.0075` n `6`; index avg `0.0078` n `27`; metal avg `-0.0021` n `21`; unknown avg `15.71` n `1182`
- 24h: commodity avg `0.1341` n `13`; crypto_alt avg `-0.1473` n `240`; crypto_major avg `0.7548` n `8`; equity avg `-0.3632` n `198`; fx avg `-0.0309` n `6`; index avg `-0.0441` n `27`; metal avg `0.0757` n `21`; unknown avg `13.6998` n `1108`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1137`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
