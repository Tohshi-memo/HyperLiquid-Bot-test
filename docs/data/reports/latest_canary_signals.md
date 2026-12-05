# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T03:22:24.503257+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.15` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0541` n `13`; crypto_alt avg `1.1524` n `240`; crypto_major avg `1.1188` n `8`; equity avg `0.336` n `169`; fx avg `-0.0017` n `6`; index avg `0.0334` n `27`; metal avg `0.0172` n `21`; unknown avg `1.1374` n `1268`
- 1h: commodity avg `0.0264` n `13`; crypto_alt avg `1.188` n `240`; crypto_major avg `0.5972` n `8`; equity avg `0.3133` n `169`; fx avg `0.0211` n `6`; index avg `0.0292` n `27`; metal avg `0.0074` n `21`; unknown avg `0.8739` n `1256`
- 4h: commodity avg `0.0335` n `13`; crypto_alt avg `0.8478` n `240`; crypto_major avg `-0.5873` n `8`; equity avg `0.5889` n `169`; fx avg `0.08` n `6`; index avg `0.0575` n `27`; metal avg `0.1834` n `21`; unknown avg `1.1347` n `1246`
- 24h: commodity avg `-0.7727` n `13`; crypto_alt avg `-11.7757` n `240`; crypto_major avg `-12.7229` n `8`; equity avg `-2.2683` n `169`; fx avg `0.0869` n `6`; index avg `-0.2718` n `27`; metal avg `0.7735` n `21`; unknown avg `1.0318` n `1015`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1189`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
