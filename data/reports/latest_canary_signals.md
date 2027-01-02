# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T05:07:29.548268+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.18` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0732` n `13`; crypto_alt avg `0.0669` n `240`; crypto_major avg `0.0041` n `8`; equity avg `0.0215` n `212`; fx avg `0.0055` n `6`; index avg `0.0057` n `27`; metal avg `0.0074` n `21`; unknown avg `-0.0409` n `1477`
- 1h: commodity avg `0.2512` n `13`; crypto_alt avg `-0.0504` n `240`; crypto_major avg `-0.2291` n `8`; equity avg `-0.341` n `212`; fx avg `0.0048` n `6`; index avg `0.0005` n `27`; metal avg `0.0087` n `21`; unknown avg `0.0284` n `1471`
- 4h: commodity avg `0.3486` n `13`; crypto_alt avg `-0.6585` n `240`; crypto_major avg `-0.2339` n `8`; equity avg `-0.3265` n `212`; fx avg `0.0043` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0489` n `21`; unknown avg `39.3746` n `1447`
- 24h: commodity avg `1.3555` n `13`; crypto_alt avg `-3.511` n `240`; crypto_major avg `-3.1487` n `8`; equity avg `-1.5987` n `212`; fx avg `-0.0304` n `6`; index avg `-0.2003` n `27`; metal avg `-0.1997` n `21`; unknown avg `2.0351` n `1117`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1929`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.153`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1468`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1442`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1365`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1216`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1198`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
