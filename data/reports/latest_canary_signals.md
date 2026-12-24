# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T08:14:15.314150+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0554` n `13`; crypto_alt avg `0.3086` n `240`; crypto_major avg `0.3866` n `8`; equity avg `-0.0613` n `196`; fx avg `0.0047` n `6`; index avg `-0.0135` n `27`; metal avg `-0.0046` n `21`; unknown avg `12.2692` n `1312`
- 1h: commodity avg `-0.0396` n `13`; crypto_alt avg `0.6166` n `240`; crypto_major avg `0.5548` n `8`; equity avg `0.0776` n `196`; fx avg `0.0103` n `6`; index avg `-0.0033` n `27`; metal avg `0.0177` n `21`; unknown avg `18.9576` n `1312`
- 4h: commodity avg `-0.1297` n `13`; crypto_alt avg `1.2544` n `240`; crypto_major avg `1.4463` n `8`; equity avg `0.2719` n `196`; fx avg `0.0208` n `6`; index avg `0.0027` n `27`; metal avg `0.2279` n `21`; unknown avg `18.7869` n `1262`
- 24h: commodity avg `-0.5354` n `13`; crypto_alt avg `1.7981` n `240`; crypto_major avg `1.88` n `8`; equity avg `1.5979` n `196`; fx avg `0.0067` n `6`; index avg `0.1069` n `27`; metal avg `0.7821` n `21`; unknown avg `31.8129` n `1074`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.134`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
