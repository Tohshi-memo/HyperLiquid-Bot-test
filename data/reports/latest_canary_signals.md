# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T09:52:29.823752+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0469` n `13`; crypto_alt avg `0.0413` n `240`; crypto_major avg `-0.0256` n `8`; equity avg `0.0364` n `206`; fx avg `-0.0066` n `6`; index avg `0.011` n `27`; metal avg `-0.0287` n `21`; unknown avg `0.3836` n `1502`
- 1h: commodity avg `-0.1646` n `13`; crypto_alt avg `0.0137` n `240`; crypto_major avg `-0.2987` n `8`; equity avg `0.1347` n `206`; fx avg `0.0208` n `6`; index avg `0.0171` n `27`; metal avg `-0.0953` n `21`; unknown avg `1.3973` n `1482`
- 4h: commodity avg `-0.328` n `13`; crypto_alt avg `0.7314` n `240`; crypto_major avg `-0.2006` n `8`; equity avg `-0.0098` n `206`; fx avg `-0.07` n `6`; index avg `-0.0246` n `27`; metal avg `-0.2046` n `21`; unknown avg `116.3483` n `1402`
- 24h: commodity avg `-1.0596` n `13`; crypto_alt avg `1.2846` n `240`; crypto_major avg `-0.7377` n `8`; equity avg `-0.8477` n `206`; fx avg `-0.1883` n `6`; index avg `-0.0456` n `27`; metal avg `-0.7883` n `21`; unknown avg `1.2609` n `1069`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1698`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1594`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1227`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
