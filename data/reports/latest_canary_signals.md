# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T00:52:27.205821+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.8901` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.6742` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0263` n `13`; crypto_alt avg `0.1123` n `239`; crypto_major avg `0.0577` n `8`; equity avg `0.1154` n `168`; fx avg `-0.0053` n `6`; index avg `0.0069` n `27`; metal avg `-0.0028` n `21`; unknown avg `1.3116` n `1261`
- 1h: commodity avg `0.0025` n `13`; crypto_alt avg `-0.3548` n `239`; crypto_major avg `-0.2886` n `8`; equity avg `-0.2601` n `168`; fx avg `-0.01` n `6`; index avg `-0.0227` n `27`; metal avg `-0.0703` n `21`; unknown avg `0.5546` n `1219`
- 4h: commodity avg `0.0012` n `13`; crypto_alt avg `1.3256` n `239`; crypto_major avg `1.7322` n `8`; equity avg `0.058` n `168`; fx avg `0.0029` n `6`; index avg `-0.0411` n `27`; metal avg `-0.1579` n `21`; unknown avg `153.0238` n `1173`
- 24h: commodity avg `-0.2364` n `13`; crypto_alt avg `1.2075` n `239`; crypto_major avg `0.62` n `8`; equity avg `2.0022` n `168`; fx avg `-0.2997` n `6`; index avg `0.188` n `27`; metal avg `-0.5868` n `21`; unknown avg `6.2929` n `1057`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.061`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.057`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0509`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `-0.0451`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0443`, n `668`, weak_sample_signal
