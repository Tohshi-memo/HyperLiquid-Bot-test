# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T03:52:28.520725+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.9031` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.656` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0311` n `13`; crypto_alt avg `-0.0111` n `240`; crypto_major avg `0.0816` n `8`; equity avg `0.0191` n `170`; fx avg `0.0` n `6`; index avg `0.0061` n `27`; metal avg `0.0012` n `21`; unknown avg `11.1603` n `1282`
- 1h: commodity avg `-0.0301` n `13`; crypto_alt avg `0.2199` n `240`; crypto_major avg `0.3112` n `8`; equity avg `0.0712` n `170`; fx avg `0.0013` n `6`; index avg `0.0103` n `27`; metal avg `0.0063` n `21`; unknown avg `6.6286` n `1260`
- 4h: commodity avg `-0.0277` n `13`; crypto_alt avg `1.3671` n `240`; crypto_major avg `1.9341` n `8`; equity avg `0.2781` n `170`; fx avg `0.0095` n `6`; index avg `0.0225` n `27`; metal avg `0.031` n `21`; unknown avg `6.9643` n `1245`
- 24h: commodity avg `-0.0598` n `13`; crypto_alt avg `3.2984` n `240`; crypto_major avg `5.204` n `8`; equity avg `3.5294` n `170`; fx avg `0.0021` n `6`; index avg `0.2823` n `27`; metal avg `0.0518` n `21`; unknown avg `212.6865` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0702`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
