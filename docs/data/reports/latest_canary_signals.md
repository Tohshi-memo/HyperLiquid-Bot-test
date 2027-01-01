# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T13:22:26.926464+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.92` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0457` n `13`; crypto_alt avg `0.1038` n `240`; crypto_major avg `0.1497` n `8`; equity avg `-0.0021` n `212`; fx avg `-0.0024` n `6`; index avg `0.0002` n `27`; metal avg `0.0049` n `21`; unknown avg `0.5548` n `1505`
- 1h: commodity avg `-0.0519` n `13`; crypto_alt avg `0.2998` n `240`; crypto_major avg `0.3028` n `8`; equity avg `0.0138` n `212`; fx avg `-0.0019` n `6`; index avg `0.0012` n `27`; metal avg `-0.0067` n `21`; unknown avg `0.3329` n `1479`
- 4h: commodity avg `-0.1279` n `13`; crypto_alt avg `1.1774` n `240`; crypto_major avg `0.8225` n `8`; equity avg `0.0371` n `212`; fx avg `-0.0043` n `6`; index avg `0.0138` n `27`; metal avg `0.0063` n `21`; unknown avg `0.8667` n `1459`
- 24h: commodity avg `0.0051` n `13`; crypto_alt avg `-0.4891` n `240`; crypto_major avg `-1.2812` n `8`; equity avg `-0.2151` n `212`; fx avg `-0.0103` n `6`; index avg `-0.0242` n `27`; metal avg `0.1939` n `21`; unknown avg `0.2153` n `1060`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1499`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1354`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1327`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1316`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1272`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
