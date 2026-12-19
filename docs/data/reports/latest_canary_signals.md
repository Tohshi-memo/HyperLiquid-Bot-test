# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T04:22:33.596495+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.8328` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.6255` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0032` n `13`; crypto_alt avg `0.0951` n `240`; crypto_major avg `0.0899` n `8`; equity avg `0.0034` n `170`; fx avg `0.0` n `6`; index avg `0.0005` n `27`; metal avg `-0.0042` n `21`; unknown avg `0.6935` n `1278`
- 1h: commodity avg `-0.0706` n `13`; crypto_alt avg `0.2526` n `240`; crypto_major avg `0.377` n `8`; equity avg `-0.0406` n `170`; fx avg `-0.0008` n `6`; index avg `-0.008` n `27`; metal avg `0.001` n `21`; unknown avg `-0.2927` n `1242`
- 4h: commodity avg `-0.0651` n `13`; crypto_alt avg `1.4558` n `240`; crypto_major avg `1.877` n `8`; equity avg `0.2515` n `170`; fx avg `0.0087` n `6`; index avg `0.0218` n `27`; metal avg `0.0442` n `21`; unknown avg `5.8098` n `1237`
- 24h: commodity avg `-0.0608` n `13`; crypto_alt avg `3.3887` n `240`; crypto_major avg `5.3963` n `8`; equity avg `3.5882` n `170`; fx avg `0.0117` n `6`; index avg `0.2737` n `27`; metal avg `0.0985` n `21`; unknown avg `213.5591` n `959`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0724`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
