# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T17:52:28.132153+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0098` n `13`; crypto_alt avg `-0.087` n `240`; crypto_major avg `0.1042` n `8`; equity avg `-0.0004` n `169`; fx avg `-0.001` n `6`; index avg `-0.0014` n `27`; metal avg `0.0007` n `21`; unknown avg `0.9342` n `1277`
- 1h: commodity avg `-0.0226` n `13`; crypto_alt avg `0.2158` n `240`; crypto_major avg `0.5284` n `8`; equity avg `0.1075` n `169`; fx avg `0.0013` n `6`; index avg `0.0272` n `27`; metal avg `0.0062` n `21`; unknown avg `1.9719` n `1233`
- 4h: commodity avg `0.0011` n `13`; crypto_alt avg `-0.3698` n `240`; crypto_major avg `0.0543` n `8`; equity avg `-0.0995` n `169`; fx avg `-0.0086` n `6`; index avg `-0.0155` n `27`; metal avg `-0.0032` n `21`; unknown avg `1.0974` n `1205`
- 24h: commodity avg `0.0102` n `13`; crypto_alt avg `-0.1211` n `240`; crypto_major avg `0.6009` n `8`; equity avg `0.1388` n `169`; fx avg `0.0118` n `6`; index avg `0.0148` n `27`; metal avg `0.0308` n `21`; unknown avg `4.5987` n `1060`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1502`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1468`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1362`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
