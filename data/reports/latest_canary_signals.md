# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T17:37:34.711133+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0451` n `13`; crypto_alt avg `-0.1948` n `240`; crypto_major avg `-0.2444` n `8`; equity avg `-0.3499` n `169`; fx avg `-0.0039` n `6`; index avg `-0.0463` n `27`; metal avg `-0.0809` n `21`; unknown avg `0.0147` n `1274`
- 1h: commodity avg `-0.0564` n `13`; crypto_alt avg `-0.526` n `240`; crypto_major avg `-0.3516` n `8`; equity avg `-0.2723` n `169`; fx avg `0.0029` n `6`; index avg `-0.0221` n `27`; metal avg `-0.0798` n `21`; unknown avg `7.8375` n `1258`
- 4h: commodity avg `-0.3853` n `13`; crypto_alt avg `-0.4667` n `240`; crypto_major avg `-0.5497` n `8`; equity avg `-1.1937` n `169`; fx avg `0.0005` n `6`; index avg `-0.0971` n `27`; metal avg `-0.2191` n `21`; unknown avg `208.5022` n `1244`
- 24h: commodity avg `-0.6152` n `13`; crypto_alt avg `-0.1752` n `240`; crypto_major avg `-1.0428` n `8`; equity avg `-3.9718` n `169`; fx avg `-0.0736` n `6`; index avg `-0.3368` n `27`; metal avg `-0.5546` n `21`; unknown avg `204.698` n `1031`

## Correlations

- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1279`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
