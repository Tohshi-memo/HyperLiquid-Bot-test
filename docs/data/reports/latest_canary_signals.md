# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T21:07:44.832609+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.33` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0214` n `13`; crypto_alt avg `0.1099` n `240`; crypto_major avg `0.2061` n `8`; equity avg `0.3124` n `212`; fx avg `-0.0116` n `6`; index avg `0.0315` n `27`; metal avg `0.0137` n `21`; unknown avg `7.8324` n `1260`
- 1h: commodity avg `-0.0007` n `13`; crypto_alt avg `-0.0297` n `240`; crypto_major avg `0.0563` n `8`; equity avg `0.2069` n `212`; fx avg `-0.0064` n `6`; index avg `0.032` n `27`; metal avg `-0.0528` n `21`; unknown avg `3.488` n `1260`
- 4h: commodity avg `0.0696` n `13`; crypto_alt avg `0.2944` n `240`; crypto_major avg `0.4563` n `8`; equity avg `0.3983` n `212`; fx avg `-0.0147` n `6`; index avg `0.0182` n `27`; metal avg `-0.108` n `21`; unknown avg `2.3385` n `1242`
- 24h: commodity avg `0.9568` n `13`; crypto_alt avg `0.6956` n `240`; crypto_major avg `2.1681` n `8`; equity avg `-0.8465` n `212`; fx avg `-0.1317` n `6`; index avg `-0.1211` n `27`; metal avg `1.3089` n `21`; unknown avg `289.5287` n `1137`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1534`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1463`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1425`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1413`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1334`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
