# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T06:22:27.307306+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `73.45` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0333` n `13`; crypto_alt avg `-0.1561` n `239`; crypto_major avg `-0.0917` n `8`; equity avg `-0.058` n `168`; fx avg `-0.0008` n `6`; index avg `-0.0012` n `27`; metal avg `-0.0047` n `20`; unknown avg `0.1726` n `1262`
- 1h: commodity avg `-0.0249` n `13`; crypto_alt avg `-0.2821` n `239`; crypto_major avg `0.2588` n `8`; equity avg `0.2279` n `168`; fx avg `-0.0075` n `6`; index avg `0.0279` n `27`; metal avg `0.0018` n `20`; unknown avg `0.53` n `1232`
- 4h: commodity avg `-0.0337` n `13`; crypto_alt avg `-0.2157` n `239`; crypto_major avg `0.3055` n `8`; equity avg `0.4442` n `168`; fx avg `-0.0032` n `6`; index avg `0.0554` n `27`; metal avg `0.0024` n `20`; unknown avg `164.1493` n `1218`
- 24h: commodity avg `0.0763` n `13`; crypto_alt avg `-1.9012` n `239`; crypto_major avg `-0.4776` n `8`; equity avg `0.7959` n `168`; fx avg `-0.0121` n `6`; index avg `0.0836` n `27`; metal avg `0.0887` n `20`; unknown avg `0.471` n `1055`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1667`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1488`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1391`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1351`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
