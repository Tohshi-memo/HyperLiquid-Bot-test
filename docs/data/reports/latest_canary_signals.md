# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T15:52:56.519122+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.15` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `-2.0458` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.6495` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.1541` n `13`; crypto_alt avg `-0.2509` n `240`; crypto_major avg `-0.244` n `8`; equity avg `-0.0622` n `209`; fx avg `-0.0015` n `6`; index avg `-0.0121` n `27`; metal avg `-0.011` n `21`; unknown avg `2.7151` n `1505`
- 1h: commodity avg `0.2448` n `13`; crypto_alt avg `-1.0266` n `240`; crypto_major avg `-0.8968` n `8`; equity avg `-0.2941` n `209`; fx avg `0.008` n `6`; index avg `-0.0491` n `27`; metal avg `-0.0485` n `21`; unknown avg `4.5583` n `1477`
- 4h: commodity avg `0.0785` n `13`; crypto_alt avg `-2.1427` n `240`; crypto_major avg `-1.7094` n `8`; equity avg `-0.8186` n `209`; fx avg `-0.0427` n `6`; index avg `-0.0599` n `27`; metal avg `0.3364` n `21`; unknown avg `4.4641` n `1459`
- 24h: commodity avg `1.0741` n `13`; crypto_alt avg `-0.3408` n `240`; crypto_major avg `1.6696` n `8`; equity avg `-1.3821` n `209`; fx avg `-0.1492` n `6`; index avg `-0.1638` n `27`; metal avg `1.3286` n `21`; unknown avg `17.9137` n `1089`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1432`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1392`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.131`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1284`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1244`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1066`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1063`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
