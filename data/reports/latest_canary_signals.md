# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T13:07:31.372884+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.37` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0031` n `13`; crypto_alt avg `0.1491` n `240`; crypto_major avg `0.3236` n `8`; equity avg `0.0517` n `212`; fx avg `-0.0005` n `6`; index avg `0.0072` n `27`; metal avg `0.0004` n `21`; unknown avg `0.1445` n `1479`
- 1h: commodity avg `-0.0154` n `13`; crypto_alt avg `0.1834` n `240`; crypto_major avg `0.1217` n `8`; equity avg `0.0283` n `212`; fx avg `0.0057` n `6`; index avg `0.0066` n `27`; metal avg `-0.0158` n `21`; unknown avg `0.2562` n `1481`
- 4h: commodity avg `-0.0843` n `13`; crypto_alt avg `1.0651` n `240`; crypto_major avg `0.6666` n `8`; equity avg `0.0107` n `212`; fx avg `-0.0018` n `6`; index avg `0.0159` n `27`; metal avg `-0.0078` n `21`; unknown avg `0.6889` n `1463`
- 24h: commodity avg `0.0182` n `13`; crypto_alt avg `-0.9005` n `240`; crypto_major avg `-1.5735` n `8`; equity avg `-0.2592` n `212`; fx avg `-0.0322` n `6`; index avg `-0.0249` n `27`; metal avg `0.2062` n `21`; unknown avg `-0.0441` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1494`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1352`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1319`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1277`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1239`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1183`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1176`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
