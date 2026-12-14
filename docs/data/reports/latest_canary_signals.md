# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T02:37:36.950174+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0957` n `13`; crypto_alt avg `0.3569` n `240`; crypto_major avg `0.1966` n `8`; equity avg `0.1993` n `169`; fx avg `0.0073` n `6`; index avg `0.014` n `27`; metal avg `-0.0048` n `21`; unknown avg `0.0227` n `1279`
- 1h: commodity avg `0.0516` n `13`; crypto_alt avg `0.7017` n `240`; crypto_major avg `0.6355` n `8`; equity avg `0.0811` n `169`; fx avg `-0.0008` n `6`; index avg `0.0017` n `27`; metal avg `0.0182` n `21`; unknown avg `2.8356` n `1259`
- 4h: commodity avg `0.2343` n `13`; crypto_alt avg `1.1042` n `240`; crypto_major avg `0.4114` n `8`; equity avg `-0.1364` n `169`; fx avg `-0.0935` n `6`; index avg `0.0184` n `27`; metal avg `-0.1416` n `21`; unknown avg `0.3386` n `1219`
- 24h: commodity avg `0.1762` n `13`; crypto_alt avg `0.3663` n `240`; crypto_major avg `0.6771` n `8`; equity avg `-0.0703` n `169`; fx avg `-0.068` n `6`; index avg `0.0372` n `27`; metal avg `-0.1249` n `21`; unknown avg `0.2697` n `1036`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1556`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1421`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1248`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
