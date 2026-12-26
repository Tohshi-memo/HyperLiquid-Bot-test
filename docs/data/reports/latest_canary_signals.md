# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T14:37:30.915385+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.006` n `13`; crypto_alt avg `0.0552` n `240`; crypto_major avg `0.0176` n `8`; equity avg `0.0045` n `198`; fx avg `0.0039` n `6`; index avg `-0.0024` n `27`; metal avg `0.0016` n `21`; unknown avg `-0.0266` n `1372`
- 1h: commodity avg `0.0055` n `13`; crypto_alt avg `-0.1218` n `240`; crypto_major avg `-0.0409` n `8`; equity avg `-0.0309` n `198`; fx avg `-0.001` n `6`; index avg `-0.0078` n `27`; metal avg `0.003` n `21`; unknown avg `-0.4238` n `1356`
- 4h: commodity avg `-0.0061` n `13`; crypto_alt avg `0.3529` n `240`; crypto_major avg `0.5385` n `8`; equity avg `0.0427` n `198`; fx avg `0.01` n `6`; index avg `-0.0055` n `27`; metal avg `0.0151` n `21`; unknown avg `3.5982` n `1342`
- 24h: commodity avg `-0.1716` n `13`; crypto_alt avg `-0.2615` n `240`; crypto_major avg `-0.4517` n `8`; equity avg `-0.0373` n `198`; fx avg `0.0518` n `6`; index avg `-0.0072` n `27`; metal avg `0.0224` n `21`; unknown avg `8.9582` n `1046`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
