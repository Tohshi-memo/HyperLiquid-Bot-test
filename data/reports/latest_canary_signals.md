# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T08:22:27.581047+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0102` n `13`; crypto_alt avg `0.1624` n `240`; crypto_major avg `0.2046` n `8`; equity avg `-0.0107` n `169`; fx avg `0.0078` n `6`; index avg `-0.0039` n `27`; metal avg `0.0335` n `21`; unknown avg `-0.0074` n `1194`
- 1h: commodity avg `0.0121` n `13`; crypto_alt avg `-0.0276` n `240`; crypto_major avg `0.0801` n `8`; equity avg `0.1166` n `169`; fx avg `-0.0047` n `6`; index avg `0.0085` n `27`; metal avg `0.1293` n `21`; unknown avg `0.2051` n `1172`
- 4h: commodity avg `-0.06` n `13`; crypto_alt avg `1.3448` n `240`; crypto_major avg `1.4691` n `8`; equity avg `0.1829` n `169`; fx avg `0.0011` n `6`; index avg `0.0349` n `27`; metal avg `0.1255` n `21`; unknown avg `0.1458` n `1146`
- 24h: commodity avg `0.1418` n `13`; crypto_alt avg `5.0889` n `240`; crypto_major avg `6.067` n `8`; equity avg `0.1009` n `169`; fx avg `-0.0939` n `6`; index avg `0.0624` n `27`; metal avg `0.1395` n `21`; unknown avg `315.1834` n `989`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1668`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1287`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1225`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.103`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
