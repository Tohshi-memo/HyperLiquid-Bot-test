# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T13:07:33.693344+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0114` n `13`; crypto_alt avg `-0.371` n `240`; crypto_major avg `-0.1337` n `8`; equity avg `-0.1067` n `169`; fx avg `-0.0195` n `6`; index avg `-0.0243` n `27`; metal avg `-0.0782` n `21`; unknown avg `-0.0468` n `1247`
- 1h: commodity avg `0.0204` n `13`; crypto_alt avg `0.3859` n `240`; crypto_major avg `0.6282` n `8`; equity avg `0.0692` n `169`; fx avg `-0.0223` n `6`; index avg `-0.0065` n `27`; metal avg `-0.0679` n `21`; unknown avg `0.9293` n `1247`
- 4h: commodity avg `-0.295` n `13`; crypto_alt avg `0.5909` n `240`; crypto_major avg `1.0887` n `8`; equity avg `0.6597` n `169`; fx avg `-0.0211` n `6`; index avg `0.0683` n `27`; metal avg `0.0526` n `21`; unknown avg `0.2027` n `1223`
- 24h: commodity avg `-0.7135` n `13`; crypto_alt avg `0.6945` n `240`; crypto_major avg `2.1517` n `8`; equity avg `0.0044` n `169`; fx avg `-0.043` n `6`; index avg `-0.1203` n `27`; metal avg `-0.9163` n `21`; unknown avg `154.8739` n `1090`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.062`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
