# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T20:22:26.523504+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0005` n `13`; crypto_alt avg `0.1607` n `240`; crypto_major avg `0.2297` n `8`; equity avg `0.0383` n `169`; fx avg `0.0` n `6`; index avg `0.0058` n `27`; metal avg `-0.0022` n `21`; unknown avg `6.2312` n `1269`
- 1h: commodity avg `0.0506` n `13`; crypto_alt avg `0.1942` n `240`; crypto_major avg `0.3088` n `8`; equity avg `0.0247` n `169`; fx avg `0.0059` n `6`; index avg `0.0015` n `27`; metal avg `-0.0047` n `21`; unknown avg `0.9786` n `1237`
- 4h: commodity avg `0.0181` n `13`; crypto_alt avg `0.2388` n `240`; crypto_major avg `0.4502` n `8`; equity avg `0.1095` n `169`; fx avg `0.0125` n `6`; index avg `0.017` n `27`; metal avg `0.0162` n `21`; unknown avg `2.593` n `1203`
- 24h: commodity avg `0.0473` n `13`; crypto_alt avg `0.2672` n `240`; crypto_major avg `1.0251` n `8`; equity avg `0.1755` n `169`; fx avg `0.0142` n `6`; index avg `0.0294` n `27`; metal avg `0.0302` n `21`; unknown avg `-0.0386` n `1042`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1448`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1447`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
