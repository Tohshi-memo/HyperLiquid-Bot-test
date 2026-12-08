# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T17:07:39.094012+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.6585` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.6407` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0264` n `13`; crypto_alt avg `-0.0357` n `240`; crypto_major avg `0.0733` n `8`; equity avg `0.0506` n `169`; fx avg `-0.0018` n `6`; index avg `0.0022` n `27`; metal avg `0.0102` n `21`; unknown avg `1.0711` n `1254`
- 1h: commodity avg `0.0532` n `13`; crypto_alt avg `-0.3883` n `240`; crypto_major avg `0.0983` n `8`; equity avg `0.2236` n `169`; fx avg `0.006` n `6`; index avg `0.0214` n `27`; metal avg `-0.0229` n `21`; unknown avg `0.0666` n `1248`
- 4h: commodity avg `-0.1096` n `13`; crypto_alt avg `-1.552` n `240`; crypto_major avg `-1.7594` n `8`; equity avg `-1.3812` n `169`; fx avg `0.0723` n `6`; index avg `-0.1187` n `27`; metal avg `-0.1009` n `21`; unknown avg `0.0606` n `1240`
- 24h: commodity avg `-0.0794` n `13`; crypto_alt avg `0.7964` n `240`; crypto_major avg `-1.5675` n `8`; equity avg `3.5741` n `169`; fx avg `0.1328` n `6`; index avg `0.0493` n `27`; metal avg `-0.1094` n `21`; unknown avg `10.928` n `1132`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1401`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1255`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
