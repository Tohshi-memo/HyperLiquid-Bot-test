# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T20:52:34.391811+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0201` n `13`; crypto_alt avg `0.0994` n `240`; crypto_major avg `-0.1762` n `8`; equity avg `0.0431` n `196`; fx avg `-0.0063` n `6`; index avg `0.0158` n `27`; metal avg `-0.0012` n `21`; unknown avg `1.903` n `1366`
- 1h: commodity avg `0.0567` n `13`; crypto_alt avg `0.0651` n `240`; crypto_major avg `-0.1221` n `8`; equity avg `0.2856` n `196`; fx avg `0.0131` n `6`; index avg `0.0451` n `27`; metal avg `0.0937` n `21`; unknown avg `12.4805` n `1334`
- 4h: commodity avg `-0.0241` n `13`; crypto_alt avg `0.8771` n `240`; crypto_major avg `0.8265` n `8`; equity avg `1.2123` n `196`; fx avg `-0.0005` n `6`; index avg `0.1319` n `27`; metal avg `0.2439` n `21`; unknown avg `12.8404` n `1334`
- 24h: commodity avg `-0.7504` n `13`; crypto_alt avg `0.725` n `240`; crypto_major avg `-0.1409` n `8`; equity avg `1.6346` n `194`; fx avg `-0.0677` n `6`; index avg `0.1878` n `27`; metal avg `0.3512` n `21`; unknown avg `9.1612` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1328`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
