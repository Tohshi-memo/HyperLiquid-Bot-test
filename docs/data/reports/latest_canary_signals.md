# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T11:37:35.621011+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0338` n `13`; crypto_alt avg `0.1129` n `240`; crypto_major avg `0.2957` n `8`; equity avg `0.1254` n `169`; fx avg `0.0154` n `6`; index avg `0.0174` n `27`; metal avg `0.026` n `21`; unknown avg `1.4862` n `1272`
- 1h: commodity avg `-0.0966` n `13`; crypto_alt avg `-0.0198` n `240`; crypto_major avg `-0.0517` n `8`; equity avg `0.1523` n `169`; fx avg `0.0293` n `6`; index avg `0.0303` n `27`; metal avg `-0.0275` n `21`; unknown avg `-0.0049` n `1254`
- 4h: commodity avg `-0.1756` n `13`; crypto_alt avg `-0.3116` n `240`; crypto_major avg `-0.4827` n `8`; equity avg `-0.3789` n `169`; fx avg `0.0341` n `6`; index avg `-0.0075` n `27`; metal avg `-0.0789` n `21`; unknown avg `0.0199` n `1078`
- 24h: commodity avg `-0.0829` n `13`; crypto_alt avg `2.6652` n `240`; crypto_major avg `3.7361` n `8`; equity avg `-0.6893` n `169`; fx avg `-0.0297` n `6`; index avg `0.0239` n `27`; metal avg `-0.0825` n `21`; unknown avg `0.4072` n `1027`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1486`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1249`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
