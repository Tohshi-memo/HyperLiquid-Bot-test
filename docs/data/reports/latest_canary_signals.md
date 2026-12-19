# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T02:52:26.762810+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5391` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0186` n `13`; crypto_alt avg `-0.2425` n `240`; crypto_major avg `-0.3647` n `8`; equity avg `-0.0744` n `170`; fx avg `0.0003` n `6`; index avg `-0.0028` n `27`; metal avg `-0.0081` n `21`; unknown avg `-0.2304` n `1282`
- 1h: commodity avg `0.0012` n `13`; crypto_alt avg `-0.237` n `240`; crypto_major avg `-0.5938` n `8`; equity avg `-0.212` n `170`; fx avg `0.0027` n `6`; index avg `-0.0002` n `27`; metal avg `-0.0091` n `21`; unknown avg `-0.448` n `1263`
- 4h: commodity avg `-0.0136` n `13`; crypto_alt avg `1.1607` n `240`; crypto_major avg `1.5666` n `8`; equity avg `0.3439` n `170`; fx avg `0.0129` n `6`; index avg `0.0211` n `27`; metal avg `0.0275` n `21`; unknown avg `0.566` n `1233`
- 24h: commodity avg `-0.0366` n `13`; crypto_alt avg `3.3197` n `240`; crypto_major avg `5.371` n `8`; equity avg `3.5868` n `170`; fx avg `0.0025` n `6`; index avg `0.2969` n `27`; metal avg `-0.0041` n `21`; unknown avg `212.6103` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0681`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
