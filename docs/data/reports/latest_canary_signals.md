# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T22:07:24.838121+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.01` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0531` n `13`; crypto_alt avg `0.1488` n `240`; crypto_major avg `0.1935` n `8`; equity avg `-0.0134` n `212`; fx avg `0.0075` n `6`; index avg `-0.0083` n `27`; metal avg `-0.0044` n `21`; unknown avg `1.5943` n `1446`
- 1h: commodity avg `0.0078` n `13`; crypto_alt avg `0.5335` n `240`; crypto_major avg `0.4578` n `8`; equity avg `-0.0776` n `212`; fx avg `0.008` n `6`; index avg `-0.017` n `27`; metal avg `0.0246` n `21`; unknown avg `2.5988` n `1434`
- 4h: commodity avg `0.1112` n `13`; crypto_alt avg `0.4989` n `240`; crypto_major avg `0.6752` n `8`; equity avg `0.5812` n `212`; fx avg `-0.0011` n `6`; index avg `0.039` n `27`; metal avg `-0.0448` n `21`; unknown avg `2.9072` n `1202`
- 24h: commodity avg `0.8677` n `13`; crypto_alt avg `0.2487` n `240`; crypto_major avg `1.4172` n `8`; equity avg `-1.0105` n `212`; fx avg `-0.141` n `6`; index avg `-0.1286` n `27`; metal avg `1.2855` n `21`; unknown avg `2.5164` n `1125`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1523`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1465`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1401`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1317`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
