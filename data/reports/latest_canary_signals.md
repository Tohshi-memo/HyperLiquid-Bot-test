# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T18:07:28.157921+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0022` n `13`; crypto_alt avg `0.0195` n `239`; crypto_major avg `-0.0158` n `8`; equity avg `-0.0927` n `168`; fx avg `-0.0014` n `6`; index avg `-0.0111` n `27`; metal avg `0.0058` n `20`; unknown avg `-0.1651` n `1253`
- 1h: commodity avg `0.04` n `13`; crypto_alt avg `-0.0772` n `239`; crypto_major avg `-0.0939` n `8`; equity avg `-0.0243` n `168`; fx avg `-0.0002` n `6`; index avg `-0.014` n `27`; metal avg `0.0066` n `20`; unknown avg `14.8325` n `1251`
- 4h: commodity avg `0.0565` n `13`; crypto_alt avg `0.5678` n `239`; crypto_major avg `0.723` n `8`; equity avg `0.3365` n `168`; fx avg `0.0079` n `6`; index avg `0.0152` n `27`; metal avg `0.0263` n `20`; unknown avg `1.4787` n `1209`
- 24h: commodity avg `0.1357` n `13`; crypto_alt avg `1.0228` n `239`; crypto_major avg `1.8906` n `8`; equity avg `1.9297` n `168`; fx avg `0.026` n `6`; index avg `0.2136` n `27`; metal avg `0.0812` n `20`; unknown avg `48.5782` n `1046`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1622`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1489`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1316`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1263`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
