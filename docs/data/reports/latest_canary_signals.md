# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T19:07:38.293505+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5121` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0089` n `13`; crypto_alt avg `-0.05` n `240`; crypto_major avg `-0.1424` n `8`; equity avg `0.1583` n `169`; fx avg `-0.0012` n `6`; index avg `0.0191` n `27`; metal avg `0.0176` n `21`; unknown avg `3.9785` n `1259`
- 1h: commodity avg `-0.0272` n `13`; crypto_alt avg `-0.1615` n `240`; crypto_major avg `-0.0069` n `8`; equity avg `0.1504` n `169`; fx avg `-0.0077` n `6`; index avg `0.0312` n `27`; metal avg `0.044` n `21`; unknown avg `3.2091` n `1257`
- 4h: commodity avg `-0.0632` n `13`; crypto_alt avg `0.346` n `240`; crypto_major avg `1.4223` n `8`; equity avg `0.4822` n `169`; fx avg `0.0376` n `6`; index avg `0.0339` n `27`; metal avg `-0.0898` n `21`; unknown avg `0.2459` n `1240`
- 24h: commodity avg `0.0155` n `13`; crypto_alt avg `1.146` n `240`; crypto_major avg `0.3403` n `8`; equity avg `4.6168` n `169`; fx avg `0.1178` n `6`; index avg `0.151` n `27`; metal avg `-0.0607` n `21`; unknown avg `11.4061` n `1132`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1345`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1335`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
