# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T19:22:27.659911+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.102` n `13`; crypto_alt avg `0.0945` n `240`; crypto_major avg `0.0768` n `8`; equity avg `-0.0394` n `212`; fx avg `-0.0039` n `6`; index avg `0.0001` n `27`; metal avg `-0.0152` n `21`; unknown avg `0.7813` n `1505`
- 1h: commodity avg `0.1278` n `13`; crypto_alt avg `-0.1629` n `240`; crypto_major avg `-0.0482` n `8`; equity avg `-0.028` n `212`; fx avg `-0.0023` n `6`; index avg `0.0001` n `27`; metal avg `0.0344` n `21`; unknown avg `24.8159` n `1439`
- 4h: commodity avg `0.2896` n `13`; crypto_alt avg `-0.1572` n `240`; crypto_major avg `0.0384` n `8`; equity avg `-0.0705` n `212`; fx avg `0.0075` n `6`; index avg `0.0041` n `27`; metal avg `0.0414` n `21`; unknown avg `21.7403` n `1411`
- 24h: commodity avg `0.1604` n `13`; crypto_alt avg `1.7375` n `240`; crypto_major avg `1.1873` n `8`; equity avg `0.5051` n `212`; fx avg `0.0347` n `6`; index avg `0.0528` n `27`; metal avg `-0.0457` n `21`; unknown avg `0.243` n `1052`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1426`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1424`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.142`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1252`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1239`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1167`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
