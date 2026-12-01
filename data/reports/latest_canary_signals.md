# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T02:52:25.181249+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.0548` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_metal_divergence: score `1.7008` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0359` n `13`; crypto_alt avg `0.182` n `239`; crypto_major avg `0.1073` n `8`; equity avg `0.2523` n `168`; fx avg `-0.0001` n `6`; index avg `0.0142` n `27`; metal avg `0.0383` n `21`; unknown avg `2.2305` n `1267`
- 1h: commodity avg `0.1728` n `13`; crypto_alt avg `1.8978` n `239`; crypto_major avg `1.9291` n `8`; equity avg `1.3223` n `168`; fx avg `0.0011` n `6`; index avg `0.128` n `27`; metal avg `0.2283` n `21`; unknown avg `4.8061` n `1255`
- 4h: commodity avg `0.1421` n `13`; crypto_alt avg `2.2769` n `239`; crypto_major avg `2.0896` n `8`; equity avg `1.5085` n `168`; fx avg `0.0184` n `6`; index avg `0.1998` n `27`; metal avg `0.0348` n `21`; unknown avg `1.2804` n `1215`
- 24h: commodity avg `-0.3114` n `13`; crypto_alt avg `2.6671` n `239`; crypto_major avg `1.8223` n `8`; equity avg `3.7211` n `168`; fx avg `-0.1894` n `6`; index avg `0.3844` n `27`; metal avg `-0.4578` n `21`; unknown avg `6.8117` n `1051`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0609`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0527`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.052`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0492`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0468`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0458`, n `668`, weak_sample_signal
