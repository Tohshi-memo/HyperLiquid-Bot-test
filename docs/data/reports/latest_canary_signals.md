# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T11:52:27.000765+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `71.65` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0073` n `13`; crypto_alt avg `0.0659` n `240`; crypto_major avg `0.0151` n `8`; equity avg `0.0299` n `212`; fx avg `0.0113` n `6`; index avg `0.0031` n `27`; metal avg `0.0014` n `21`; unknown avg `0.6204` n `1505`
- 1h: commodity avg `0.0014` n `13`; crypto_alt avg `0.2947` n `240`; crypto_major avg `-0.018` n `8`; equity avg `0.0121` n `212`; fx avg `0.0024` n `6`; index avg `0.0005` n `27`; metal avg `0.0101` n `21`; unknown avg `0.81` n `1479`
- 4h: commodity avg `-0.0466` n `13`; crypto_alt avg `0.6672` n `240`; crypto_major avg `0.6494` n `8`; equity avg `-0.0673` n `212`; fx avg `0.0035` n `6`; index avg `-0.007` n `27`; metal avg `0.0176` n `21`; unknown avg `1.4391` n `1419`
- 24h: commodity avg `-0.0734` n `13`; crypto_alt avg `-0.8532` n `240`; crypto_major avg `-1.5472` n `8`; equity avg `-0.5633` n `212`; fx avg `-0.0531` n `6`; index avg `-0.0587` n `27`; metal avg `0.1245` n `21`; unknown avg `-0.0054` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1494`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1331`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1297`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.12`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
