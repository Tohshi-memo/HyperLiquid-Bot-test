# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T15:37:37.267500+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.18` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `-1.8057` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.4456` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.4322` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0143` n `13`; crypto_alt avg `-0.572` n `240`; crypto_major avg `-0.5378` n `8`; equity avg `-0.3496` n `209`; fx avg `0.0142` n `6`; index avg `-0.0399` n `27`; metal avg `-0.0791` n `21`; unknown avg `0.8676` n `1505`
- 1h: commodity avg `0.1102` n `13`; crypto_alt avg `-1.4582` n `240`; crypto_major avg `-1.4895` n `8`; equity avg `-0.622` n `209`; fx avg `0.0162` n `6`; index avg `-0.0573` n `27`; metal avg `-0.1615` n `21`; unknown avg `2.8092` n `1477`
- 4h: commodity avg `-0.0662` n `13`; crypto_alt avg `-1.7916` n `240`; crypto_major avg `-1.4993` n `8`; equity avg `-0.8103` n `209`; fx avg `-0.0534` n `6`; index avg `-0.0537` n `27`; metal avg `0.3064` n `21`; unknown avg `3.5994` n `1463`
- 24h: commodity avg `0.9198` n `13`; crypto_alt avg `0.0838` n `240`; crypto_major avg `2.2249` n `8`; equity avg `-1.1312` n `209`; fx avg `-0.1342` n `6`; index avg `-0.1342` n `27`; metal avg `1.3646` n `21`; unknown avg `16.523` n `1089`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1463`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1434`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1322`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1294`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1262`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
