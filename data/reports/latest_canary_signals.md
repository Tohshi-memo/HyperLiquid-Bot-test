# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T14:22:32.995579+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0024` n `13`; crypto_alt avg `-0.0666` n `240`; crypto_major avg `-0.0955` n `8`; equity avg `-0.0101` n `198`; fx avg `-0.0013` n `6`; index avg `-0.0023` n `27`; metal avg `-0.0005` n `21`; unknown avg `-0.0644` n `1376`
- 1h: commodity avg `-0.0044` n `13`; crypto_alt avg `-0.1666` n `240`; crypto_major avg `-0.077` n `8`; equity avg `-0.0446` n `198`; fx avg `0.0103` n `6`; index avg `-0.009` n `27`; metal avg `-0.0033` n `21`; unknown avg `2.024` n `1358`
- 4h: commodity avg `-0.0023` n `13`; crypto_alt avg `0.1932` n `240`; crypto_major avg `0.5683` n `8`; equity avg `0.0416` n `198`; fx avg `0.005` n `6`; index avg `-0.0026` n `27`; metal avg `0.0137` n `21`; unknown avg `3.6433` n `1342`
- 24h: commodity avg `-0.1621` n `13`; crypto_alt avg `-0.6529` n `240`; crypto_major avg `-0.9497` n `8`; equity avg `-0.0764` n `198`; fx avg `0.0507` n `6`; index avg `-0.0067` n `27`; metal avg `0.0272` n `21`; unknown avg `163.3286` n `1048`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
