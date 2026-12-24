# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T07:22:27.486937+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0221` n `13`; crypto_alt avg `0.1289` n `240`; crypto_major avg `0.1529` n `8`; equity avg `0.0247` n `196`; fx avg `-0.0023` n `6`; index avg `-0.0008` n `27`; metal avg `0.0127` n `21`; unknown avg `1.2502` n `1366`
- 1h: commodity avg `0.0092` n `13`; crypto_alt avg `-0.0086` n `240`; crypto_major avg `-0.0667` n `8`; equity avg `-0.029` n `196`; fx avg `0.0138` n `6`; index avg `-0.0148` n `27`; metal avg `-0.0819` n `21`; unknown avg `0.0173` n `1334`
- 4h: commodity avg `-0.149` n `13`; crypto_alt avg `0.5818` n `240`; crypto_major avg `1.1379` n `8`; equity avg `0.1528` n `196`; fx avg `0.0084` n `6`; index avg `-0.0031` n `27`; metal avg `0.2593` n `21`; unknown avg `2.3903` n `1281`
- 24h: commodity avg `-0.6248` n `13`; crypto_alt avg `1.3619` n `240`; crypto_major avg `1.4318` n `8`; equity avg `1.7028` n `196`; fx avg `-0.0174` n `6`; index avg `0.1246` n `27`; metal avg `0.8228` n `21`; unknown avg `27.0301` n `1078`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1335`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1219`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
