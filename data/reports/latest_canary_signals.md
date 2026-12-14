# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T13:52:45.967010+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0005` n `13`; crypto_alt avg `0.1418` n `240`; crypto_major avg `0.2239` n `8`; equity avg `0.1646` n `169`; fx avg `0.0126` n `6`; index avg `0.0253` n `27`; metal avg `0.0448` n `21`; unknown avg `0.1719` n `1281`
- 1h: commodity avg `-0.0159` n `13`; crypto_alt avg `0.3442` n `240`; crypto_major avg `0.3825` n `8`; equity avg `0.0293` n `169`; fx avg `-0.0138` n `6`; index avg `0.0201` n `27`; metal avg `0.0014` n `21`; unknown avg `0.3807` n `1263`
- 4h: commodity avg `-0.2332` n `13`; crypto_alt avg `0.0714` n `240`; crypto_major avg `0.6591` n `8`; equity avg `-0.2079` n `169`; fx avg `-0.044` n `6`; index avg `-0.0015` n `27`; metal avg `0.2981` n `21`; unknown avg `0.1415` n `1251`
- 24h: commodity avg `-0.0483` n `13`; crypto_alt avg `-0.2839` n `240`; crypto_major avg `-0.3786` n `8`; equity avg `-0.8636` n `169`; fx avg `-0.0358` n `6`; index avg `-0.0394` n `27`; metal avg `-0.2997` n `21`; unknown avg `0.4517` n `1015`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1591`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1176`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1075`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
