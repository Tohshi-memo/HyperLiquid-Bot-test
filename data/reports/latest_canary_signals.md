# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T09:07:29.111438+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.033` n `13`; crypto_alt avg `-0.1211` n `240`; crypto_major avg `0.0009` n `8`; equity avg `-0.1626` n `206`; fx avg `0.0192` n `6`; index avg `-0.0243` n `27`; metal avg `0.0279` n `21`; unknown avg `0.2157` n `1375`
- 1h: commodity avg `0.1532` n `13`; crypto_alt avg `0.4391` n `240`; crypto_major avg `0.6086` n `8`; equity avg `-0.0251` n `206`; fx avg `0.0498` n `6`; index avg `-0.0236` n `27`; metal avg `0.2338` n `21`; unknown avg `5.9798` n `1376`
- 4h: commodity avg `0.056` n `13`; crypto_alt avg `-0.3621` n `240`; crypto_major avg `-0.7487` n `8`; equity avg `-0.122` n `206`; fx avg `0.048` n `6`; index avg `-0.0094` n `27`; metal avg `0.3104` n `21`; unknown avg `2.2939` n `1304`
- 24h: commodity avg `-0.2704` n `13`; crypto_alt avg `1.8205` n `240`; crypto_major avg `0.9121` n `8`; equity avg `1.7794` n `206`; fx avg `-0.0906` n `6`; index avg `0.1464` n `27`; metal avg `0.6037` n `21`; unknown avg `5.7596` n `1042`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1267`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1036`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
