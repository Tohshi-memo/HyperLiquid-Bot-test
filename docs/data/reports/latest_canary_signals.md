# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T08:52:36.103296+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0416` n `13`; crypto_alt avg `0.1095` n `240`; crypto_major avg `0.2413` n `8`; equity avg `0.0258` n `169`; fx avg `-0.0234` n `6`; index avg `0.0115` n `27`; metal avg `0.0258` n `21`; unknown avg `0.3155` n `1209`
- 1h: commodity avg `-0.0185` n `13`; crypto_alt avg `-0.2759` n `240`; crypto_major avg `-0.3801` n `8`; equity avg `-0.0849` n `169`; fx avg `0.0308` n `6`; index avg `-0.0069` n `27`; metal avg `-0.1779` n `21`; unknown avg `-0.027` n `1087`
- 4h: commodity avg `-0.0749` n `13`; crypto_alt avg `-0.4355` n `240`; crypto_major avg `-0.2812` n `8`; equity avg `0.1058` n `169`; fx avg `-0.0281` n `6`; index avg `0.0091` n `27`; metal avg `-0.2117` n `21`; unknown avg `-0.0283` n `1059`
- 24h: commodity avg `0.1768` n `13`; crypto_alt avg `-0.5617` n `240`; crypto_major avg `-1.2651` n `8`; equity avg `-0.8706` n `169`; fx avg `-0.0233` n `6`; index avg `-0.0409` n `27`; metal avg `-0.553` n `21`; unknown avg `661.5522` n `992`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1642`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1247`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
