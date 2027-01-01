# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T00:37:27.844980+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0381` n `13`; crypto_alt avg `-0.1151` n `240`; crypto_major avg `-0.0035` n `8`; equity avg `-0.0121` n `212`; fx avg `0.0005` n `6`; index avg `-0.0026` n `27`; metal avg `0.0022` n `21`; unknown avg `-0.008` n `1503`
- 1h: commodity avg `-0.1135` n `13`; crypto_alt avg `0.0712` n `240`; crypto_major avg `0.254` n `8`; equity avg `-0.0138` n `212`; fx avg `0.0084` n `6`; index avg `-0.0004` n `27`; metal avg `-0.0086` n `21`; unknown avg `1.3395` n `1393`
- 4h: commodity avg `-0.0165` n `13`; crypto_alt avg `0.3644` n `240`; crypto_major avg `0.2961` n `8`; equity avg `-0.2175` n `212`; fx avg `0.0165` n `6`; index avg `-0.0075` n `27`; metal avg `-0.0493` n `21`; unknown avg `0.4594` n `1138`
- 24h: commodity avg `0.8585` n `13`; crypto_alt avg `-1.6042` n `240`; crypto_major avg `-0.9742` n `8`; equity avg `-1.2439` n `212`; fx avg `-0.0848` n `6`; index avg `-0.1102` n `27`; metal avg `1.3054` n `21`; unknown avg `0.5999` n `1073`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1391`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1352`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1337`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1264`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
