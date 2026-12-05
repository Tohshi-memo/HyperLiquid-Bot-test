# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T10:22:22.969488+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0023` n `13`; crypto_alt avg `-0.2542` n `240`; crypto_major avg `-0.1099` n `8`; equity avg `-0.0726` n `169`; fx avg `0.0008` n `6`; index avg `-0.0009` n `27`; metal avg `0.0055` n `21`; unknown avg `0.1523` n `1269`
- 1h: commodity avg `0.0068` n `13`; crypto_alt avg `0.3447` n `240`; crypto_major avg `1.0004` n `8`; equity avg `0.0823` n `169`; fx avg `-0.0066` n `6`; index avg `0.0112` n `27`; metal avg `0.0284` n `21`; unknown avg `40.6267` n `1257`
- 4h: commodity avg `0.0396` n `13`; crypto_alt avg `-0.6117` n `240`; crypto_major avg `-0.2684` n `8`; equity avg `-0.2325` n `169`; fx avg `-0.0253` n `6`; index avg `-0.0171` n `27`; metal avg `-0.0053` n `21`; unknown avg `2.9226` n `1215`
- 24h: commodity avg `-0.3709` n `13`; crypto_alt avg `-10.7465` n `240`; crypto_major avg `-10.2535` n `8`; equity avg `-1.8115` n `169`; fx avg `0.0131` n `6`; index avg `-0.1692` n `27`; metal avg `1.0326` n `21`; unknown avg `3.5487` n `1067`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1065`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1033`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
