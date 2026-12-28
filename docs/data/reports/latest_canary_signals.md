# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T16:22:32.525883+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.12` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.031` n `13`; crypto_alt avg `-0.2448` n `240`; crypto_major avg `-0.2506` n `8`; equity avg `-0.0005` n `206`; fx avg `0.0054` n `6`; index avg `0.0074` n `27`; metal avg `-0.0467` n `21`; unknown avg `0.0171` n `1370`
- 1h: commodity avg `0.0141` n `13`; crypto_alt avg `-0.6128` n `240`; crypto_major avg `-0.3533` n `8`; equity avg `-0.4996` n `206`; fx avg `0.0001` n `6`; index avg `-0.0328` n `27`; metal avg `-0.0091` n `21`; unknown avg `0.0045` n `1298`
- 4h: commodity avg `-0.558` n `13`; crypto_alt avg `-0.3671` n `240`; crypto_major avg `0.1075` n `8`; equity avg `0.4941` n `206`; fx avg `-0.0328` n `6`; index avg `0.0633` n `27`; metal avg `-0.0022` n `21`; unknown avg `0.619` n `1298`
- 24h: commodity avg `-0.9012` n `13`; crypto_alt avg `-3.9542` n `240`; crypto_major avg `-3.0157` n `8`; equity avg `-1.9335` n `206`; fx avg `0.0782` n `6`; index avg `-0.1131` n `27`; metal avg `-0.4958` n `21`; unknown avg `2.656` n `979`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1846`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1352`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
