# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T03:22:30.906602+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.84` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.01` n `13`; crypto_alt avg `-0.1087` n `240`; crypto_major avg `-0.1382` n `8`; equity avg `0.02` n `212`; fx avg `0.0023` n `6`; index avg `0.002` n `27`; metal avg `-0.0001` n `21`; unknown avg `0.1356` n `1503`
- 1h: commodity avg `-0.0013` n `13`; crypto_alt avg `0.2432` n `240`; crypto_major avg `0.2482` n `8`; equity avg `0.0995` n `212`; fx avg `0.0218` n `6`; index avg `0.0117` n `27`; metal avg `0.0245` n `21`; unknown avg `3.6543` n `1481`
- 4h: commodity avg `-0.0696` n `13`; crypto_alt avg `0.5155` n `240`; crypto_major avg `0.3035` n `8`; equity avg `0.1836` n `212`; fx avg `0.0429` n `6`; index avg `0.0163` n `27`; metal avg `-0.0514` n `21`; unknown avg `0.5988` n `1387`
- 24h: commodity avg `0.5172` n `13`; crypto_alt avg `-1.8074` n `240`; crypto_major avg `-1.7978` n `8`; equity avg `-1.2769` n `212`; fx avg `0.0034` n `6`; index avg `-0.1466` n `27`; metal avg `0.0421` n `21`; unknown avg `0.5448` n `1069`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1461`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.142`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1378`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.13`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1271`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1177`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0902`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
