# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T04:07:31.954907+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.7195` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5116` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0371` n `13`; crypto_alt avg `-0.0341` n `240`; crypto_major avg `-0.0043` n `8`; equity avg `0.0182` n `170`; fx avg `-0.0008` n `6`; index avg `-0.0042` n `27`; metal avg `0.0117` n `21`; unknown avg `-0.1162` n `1246`
- 1h: commodity avg `-0.0625` n `13`; crypto_alt avg `0.1184` n `240`; crypto_major avg `0.2465` n `8`; equity avg `0.0165` n `170`; fx avg `-0.0001` n `6`; index avg `0.0052` n `27`; metal avg `0.0107` n `21`; unknown avg `-0.2549` n `1242`
- 4h: commodity avg `-0.0738` n `13`; crypto_alt avg `1.35` n `240`; crypto_major avg `1.7681` n `8`; equity avg `0.2565` n `170`; fx avg `0.0087` n `6`; index avg `0.0182` n `27`; metal avg `0.0486` n `21`; unknown avg `5.591` n `1243`
- 24h: commodity avg `-0.0956` n `13`; crypto_alt avg `3.324` n `240`; crypto_major avg `5.2014` n `8`; equity avg `3.6646` n `170`; fx avg `-0.004` n `6`; index avg `0.2924` n `27`; metal avg `0.1019` n `21`; unknown avg `212.8638` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0717`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
