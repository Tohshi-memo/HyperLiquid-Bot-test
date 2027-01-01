# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T18:07:42.584011+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1224` n `13`; crypto_alt avg `-0.1529` n `240`; crypto_major avg `-0.0943` n `8`; equity avg `-0.0238` n `212`; fx avg `0.0044` n `6`; index avg `0.0013` n `27`; metal avg `-0.0077` n `21`; unknown avg `13.6302` n `1485`
- 1h: commodity avg `0.1863` n `13`; crypto_alt avg `-0.3433` n `240`; crypto_major avg `-0.1989` n `8`; equity avg `-0.0176` n `212`; fx avg `-0.0023` n `6`; index avg `0.0031` n `27`; metal avg `-0.028` n `21`; unknown avg `9.0054` n `1475`
- 4h: commodity avg `0.2177` n `13`; crypto_alt avg `-0.0889` n `240`; crypto_major avg `0.0072` n `8`; equity avg `-0.0175` n `212`; fx avg `0.0041` n `6`; index avg `-0.0236` n `27`; metal avg `0.0166` n `21`; unknown avg `10.7945` n `1455`
- 24h: commodity avg `0.1703` n `13`; crypto_alt avg `2.2488` n `240`; crypto_major avg `1.6108` n `8`; equity avg `0.7239` n `212`; fx avg `0.0327` n `6`; index avg `0.0632` n `27`; metal avg `-0.096` n `21`; unknown avg `0.4595` n `1060`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.154`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1449`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1436`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1405`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1307`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1263`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1219`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
