# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T12:37:32.579608+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0095` n `13`; crypto_alt avg `0.071` n `240`; crypto_major avg `0.2098` n `8`; equity avg `0.033` n `198`; fx avg `-0.0026` n `6`; index avg `-0.0022` n `27`; metal avg `0.0115` n `21`; unknown avg `0.7281` n `1365`
- 1h: commodity avg `0.1801` n `13`; crypto_alt avg `0.0461` n `240`; crypto_major avg `0.2018` n `8`; equity avg `0.0288` n `198`; fx avg `-0.0087` n `6`; index avg `-0.0004` n `27`; metal avg `0.0357` n `21`; unknown avg `0.3084` n `1334`
- 4h: commodity avg `0.1138` n `13`; crypto_alt avg `0.303` n `240`; crypto_major avg `0.8663` n `8`; equity avg `0.121` n `198`; fx avg `-0.0359` n `6`; index avg `0.017` n `27`; metal avg `0.0435` n `21`; unknown avg `0.757` n `1326`
- 24h: commodity avg `-0.1264` n `13`; crypto_alt avg `1.4647` n `240`; crypto_major avg `2.5026` n `8`; equity avg `0.2639` n `198`; fx avg `-0.0134` n `6`; index avg `-0.0114` n `27`; metal avg `0.1156` n `21`; unknown avg `0.3749` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1223`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0604`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
