# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T21:52:36.213419+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.36` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.028` n `13`; crypto_alt avg `-0.1475` n `240`; crypto_major avg `-0.1857` n `8`; equity avg `-0.009` n `212`; fx avg `-0.0017` n `6`; index avg `-0.0004` n `27`; metal avg `0.0235` n `21`; unknown avg `0.3154` n `1504`
- 1h: commodity avg `-0.0238` n `13`; crypto_alt avg `0.4948` n `240`; crypto_major avg `0.4703` n `8`; equity avg `0.2473` n `212`; fx avg `-0.0111` n `6`; index avg `0.0228` n `27`; metal avg `0.0427` n `21`; unknown avg `7.6991` n `1256`
- 4h: commodity avg `-0.0094` n `13`; crypto_alt avg `0.6051` n `240`; crypto_major avg `0.6825` n `8`; equity avg `0.692` n `212`; fx avg `-0.0064` n `6`; index avg `0.0708` n `27`; metal avg `0.0018` n `21`; unknown avg `2.7697` n `1238`
- 24h: commodity avg `0.8165` n `13`; crypto_alt avg `0.4309` n `240`; crypto_major avg `1.389` n `8`; equity avg `-0.9146` n `212`; fx avg `-0.1379` n `6`; index avg `-0.1168` n `27`; metal avg `1.2942` n `21`; unknown avg `4.9721` n `1125`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1522`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1458`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1408`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1398`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1327`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
