# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T09:52:37.048190+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0114` n `13`; crypto_alt avg `0.1789` n `240`; crypto_major avg `0.092` n `8`; equity avg `0.1473` n `209`; fx avg `0.0182` n `6`; index avg `0.0155` n `27`; metal avg `0.0287` n `21`; unknown avg `0.0754` n `1507`
- 1h: commodity avg `0.1094` n `13`; crypto_alt avg `-0.1237` n `240`; crypto_major avg `-0.2337` n `8`; equity avg `0.1127` n `209`; fx avg `0.0869` n `6`; index avg `0.0228` n `27`; metal avg `0.1563` n `21`; unknown avg `0.9248` n `1465`
- 4h: commodity avg `0.2777` n `13`; crypto_alt avg `-0.2689` n `240`; crypto_major avg `-0.6098` n `8`; equity avg `-0.4941` n `209`; fx avg `0.1178` n `6`; index avg `-0.0433` n `27`; metal avg `-0.0754` n `21`; unknown avg `2.8195` n `1396`
- 24h: commodity avg `0.7845` n `13`; crypto_alt avg `2.0373` n `240`; crypto_major avg `2.9393` n `8`; equity avg `-0.905` n `209`; fx avg `-0.0021` n `6`; index avg `-0.178` n `27`; metal avg `1.036` n `21`; unknown avg `15.8139` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1651`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1635`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.136`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
