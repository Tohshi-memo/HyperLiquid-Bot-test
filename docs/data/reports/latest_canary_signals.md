# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T15:37:52.612727+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.6568` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.6546` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0` n `5`; crypto_alt avg `-0.0075` n `240`; crypto_major avg `0.0056` n `8`; equity avg `-0.0017` n `70`; fx avg `0.0` n `1`; index avg `0.0` n `20`; metal avg `0.0015` n `15`; unknown avg `6.7677` n `1363`
- 1h: commodity avg `0.0` n `5`; crypto_alt avg `-0.3906` n `240`; crypto_major avg `-0.3555` n `8`; equity avg `-0.1013` n `70`; fx avg `0.0` n `1`; index avg `0.0` n `20`; metal avg `0.0028` n `15`; unknown avg `4.5476` n `1347`
- 4h: commodity avg `0.0` n `5`; crypto_alt avg `-1.5605` n `240`; crypto_major avg `-1.6546` n `8`; equity avg `-0.2463` n `70`; fx avg `0.0` n `1`; index avg `0.0` n `20`; metal avg `0.0022` n `15`; unknown avg `6.8416` n `1334`
- 24h: commodity avg `0.0` n `5`; crypto_alt avg `-0.9822` n `240`; crypto_major avg `-0.6639` n `8`; equity avg `-0.6227` n `70`; fx avg `0.0` n `1`; index avg `0.0` n `20`; metal avg `-0.0024` n `15`; unknown avg `6.8155` n `1110`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0547`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0532`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0507`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0505`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0487`, n `668`, weak_sample_signal
