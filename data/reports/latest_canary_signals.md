# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T20:22:29.617499+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.31` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0078` n `13`; crypto_alt avg `0.0965` n `240`; crypto_major avg `0.0453` n `8`; equity avg `0.2834` n `212`; fx avg `0.0014` n `6`; index avg `0.0306` n `27`; metal avg `0.0225` n `21`; unknown avg `3.2981` n `1508`
- 1h: commodity avg `-0.0066` n `13`; crypto_alt avg `-0.0311` n `240`; crypto_major avg `0.1217` n `8`; equity avg `0.5659` n `212`; fx avg `-0.0004` n `6`; index avg `0.0456` n `27`; metal avg `0.0263` n `21`; unknown avg `2.3442` n `1458`
- 4h: commodity avg `-0.0478` n `13`; crypto_alt avg `-0.0515` n `240`; crypto_major avg `0.0608` n `8`; equity avg `0.3523` n `212`; fx avg `-0.0286` n `6`; index avg `-0.0014` n `27`; metal avg `0.0304` n `21`; unknown avg `5.0688` n `1458`
- 24h: commodity avg `1.099` n `13`; crypto_alt avg `0.5543` n `240`; crypto_major avg `1.7401` n `8`; equity avg `-0.6563` n `212`; fx avg `-0.1282` n `6`; index avg `-0.1062` n `27`; metal avg `1.3562` n `21`; unknown avg `3.6965` n `1077`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1526`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1458`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1413`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1396`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1273`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.11`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
