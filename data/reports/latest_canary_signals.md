# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T20:37:40.084393+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0297` n `13`; crypto_alt avg `0.0436` n `240`; crypto_major avg `0.1334` n `8`; equity avg `0.0389` n `196`; fx avg `0.0083` n `6`; index avg `0.0058` n `27`; metal avg `0.0341` n `21`; unknown avg `12.98` n `1366`
- 1h: commodity avg `0.0786` n `13`; crypto_alt avg `0.141` n `240`; crypto_major avg `0.0681` n `8`; equity avg `0.2571` n `196`; fx avg `0.0136` n `6`; index avg `0.0318` n `27`; metal avg `0.1095` n `21`; unknown avg `11.5912` n `1334`
- 4h: commodity avg `0.0083` n `13`; crypto_alt avg `0.8215` n `240`; crypto_major avg `1.0622` n `8`; equity avg `0.944` n `196`; fx avg `-0.0043` n `6`; index avg `0.0998` n `27`; metal avg `0.2559` n `21`; unknown avg `12.2378` n `1334`
- 24h: commodity avg `-0.7451` n `13`; crypto_alt avg `1.3763` n `240`; crypto_major avg `1.2246` n `8`; equity avg `1.766` n `194`; fx avg `-0.0587` n `6`; index avg `0.1819` n `27`; metal avg `0.3834` n `21`; unknown avg `13.5456` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1362`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0714`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
