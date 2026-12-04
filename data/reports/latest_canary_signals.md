# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T02:22:27.251031+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.904` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.8865` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-1.5635` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0457` n `13`; crypto_alt avg `-0.1056` n `240`; crypto_major avg `-0.1909` n `8`; equity avg `-0.7151` n `169`; fx avg `-0.0092` n `6`; index avg `-0.0755` n `27`; metal avg `-0.0226` n `21`; unknown avg `0.38` n `1267`
- 1h: commodity avg `-0.0931` n `13`; crypto_alt avg `-0.4205` n `240`; crypto_major avg `-0.7459` n `8`; equity avg `-0.644` n `169`; fx avg `0.0348` n `6`; index avg `-0.0985` n `27`; metal avg `-0.147` n `21`; unknown avg `167.6455` n `1243`
- 4h: commodity avg `-0.032` n `13`; crypto_alt avg `-1.6793` n `240`; crypto_major avg `-1.9912` n `8`; equity avg `-0.4277` n `169`; fx avg `-0.0356` n `6`; index avg `-0.0872` n `27`; metal avg `-0.1047` n `21`; unknown avg `208.1375` n `1229`
- 24h: commodity avg `-0.3676` n `13`; crypto_alt avg `-2.9684` n `240`; crypto_major avg `-4.5176` n `8`; equity avg `2.0501` n `169`; fx avg `-0.0798` n `6`; index avg `0.1089` n `27`; metal avg `0.1408` n `21`; unknown avg `364.9383` n `1014`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1109`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0612`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.056`, n `668`, weak_sample_signal
