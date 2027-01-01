# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T15:37:32.004193+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0088` n `13`; crypto_alt avg `-0.1014` n `240`; crypto_major avg `-0.1933` n `8`; equity avg `-0.0135` n `212`; fx avg `0.0028` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0031` n `21`; unknown avg `1.0667` n `1503`
- 1h: commodity avg `0.0058` n `13`; crypto_alt avg `0.2431` n `240`; crypto_major avg `0.264` n `8`; equity avg `0.0887` n `212`; fx avg `0.0029` n `6`; index avg `-0.0263` n `27`; metal avg `0.0093` n `21`; unknown avg `0.8033` n `1477`
- 4h: commodity avg `-0.0583` n `13`; crypto_alt avg `0.054` n `240`; crypto_major avg `-0.2176` n `8`; equity avg `-0.0227` n `212`; fx avg `0.0176` n `6`; index avg `-0.0324` n `27`; metal avg `-0.0315` n `21`; unknown avg `0.4772` n `1465`
- 24h: commodity avg `-0.0629` n `13`; crypto_alt avg `1.0579` n `240`; crypto_major avg `-0.309` n `8`; equity avg `0.1123` n `212`; fx avg `-0.0058` n `6`; index avg `-0.0464` n `27`; metal avg `-0.252` n `21`; unknown avg `0.1126` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1482`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1422`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1365`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1328`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.131`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1233`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1197`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
