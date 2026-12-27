# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T15:37:50.296607+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.0024` n `13`; crypto_alt avg `0.0774` n `240`; crypto_major avg `0.104` n `8`; equity avg `0.0253` n `206`; fx avg `0.0` n `6`; index avg `0.0023` n `27`; metal avg `0.0193` n `21`; unknown avg `0.4115` n `1373`
- 1h: commodity avg `-0.027` n `13`; crypto_alt avg `-0.1191` n `240`; crypto_major avg `-0.0017` n `8`; equity avg `0.0525` n `206`; fx avg `-0.0052` n `6`; index avg `0.0088` n `27`; metal avg `0.0307` n `21`; unknown avg `1.0177` n `1347`
- 4h: commodity avg `0.0132` n `13`; crypto_alt avg `0.0607` n `240`; crypto_major avg `0.2494` n `8`; equity avg `0.1432` n `206`; fx avg `-0.0141` n `6`; index avg `0.0069` n `27`; metal avg `0.037` n `21`; unknown avg `1.5645` n `1329`
- 24h: commodity avg `-0.0263` n `13`; crypto_alt avg `0.2358` n `240`; crypto_major avg `0.3362` n `8`; equity avg `0.4729` n `203`; fx avg `-0.0427` n `6`; index avg `0.0307` n `27`; metal avg `0.0733` n `21`; unknown avg `203.5617` n `1049`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
