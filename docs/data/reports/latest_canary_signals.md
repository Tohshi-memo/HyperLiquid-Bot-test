# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T21:07:30.869987+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0207` n `13`; crypto_alt avg `0.0966` n `240`; crypto_major avg `0.0674` n `8`; equity avg `0.0069` n `169`; fx avg `0.0034` n `6`; index avg `0.0054` n `27`; metal avg `0.0027` n `21`; unknown avg `13.8747` n `1248`
- 1h: commodity avg `0.0073` n `13`; crypto_alt avg `-0.0915` n `240`; crypto_major avg `0.0541` n `8`; equity avg `-0.0054` n `169`; fx avg `0.0034` n `6`; index avg `-0.0014` n `27`; metal avg `0.0056` n `21`; unknown avg `8.7155` n `1196`
- 4h: commodity avg `-0.0918` n `13`; crypto_alt avg `-0.0894` n `240`; crypto_major avg `-0.167` n `8`; equity avg `-0.0303` n `169`; fx avg `0.0168` n `6`; index avg `-0.0067` n `27`; metal avg `0.0051` n `21`; unknown avg `3.6383` n `1184`
- 24h: commodity avg `-0.1025` n `13`; crypto_alt avg `0.2404` n `240`; crypto_major avg `1.4461` n `8`; equity avg `0.5507` n `169`; fx avg `-0.0037` n `6`; index avg `0.0105` n `27`; metal avg `0.0974` n `21`; unknown avg `2.4403` n `1055`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1603`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1255`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0995`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
