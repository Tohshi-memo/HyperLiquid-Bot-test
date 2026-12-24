# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T03:22:32.681380+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0297` n `13`; crypto_alt avg `-0.0223` n `240`; crypto_major avg `0.0008` n `8`; equity avg `-0.0014` n `196`; fx avg `0.0166` n `6`; index avg `0.0007` n `27`; metal avg `-0.0345` n `21`; unknown avg `1.0159` n `1367`
- 1h: commodity avg `-0.0252` n `13`; crypto_alt avg `-0.1448` n `240`; crypto_major avg `-0.2173` n `8`; equity avg `0.0864` n `196`; fx avg `0.007` n `6`; index avg `0.006` n `27`; metal avg `0.0456` n `21`; unknown avg `1.9796` n `1349`
- 4h: commodity avg `-0.0751` n `13`; crypto_alt avg `-0.1` n `240`; crypto_major avg `-0.0012` n `8`; equity avg `-0.4492` n `196`; fx avg `0.0321` n `6`; index avg `-0.0877` n `27`; metal avg `0.0726` n `21`; unknown avg `0.5649` n `1334`
- 24h: commodity avg `-0.7481` n `13`; crypto_alt avg `1.2035` n `240`; crypto_major avg `0.9232` n `8`; equity avg `2.0015` n `196`; fx avg `-0.0248` n `6`; index avg `0.1779` n `27`; metal avg `0.495` n `21`; unknown avg `3.7358` n `1102`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.13`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
