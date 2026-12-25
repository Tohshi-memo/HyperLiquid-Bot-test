# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T22:52:28.943340+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.068` n `13`; crypto_alt avg `-0.0933` n `240`; crypto_major avg `-0.1418` n `8`; equity avg `-0.0112` n `198`; fx avg `0.0186` n `6`; index avg `-0.0004` n `27`; metal avg `-0.0015` n `21`; unknown avg `3.1427` n `1368`
- 1h: commodity avg `-0.0465` n `13`; crypto_alt avg `-0.2028` n `240`; crypto_major avg `0.0774` n `8`; equity avg `-0.0399` n `198`; fx avg `0.0186` n `6`; index avg `-0.0019` n `27`; metal avg `-0.0103` n `21`; unknown avg `4.2762` n `1350`
- 4h: commodity avg `0.0461` n `13`; crypto_alt avg `0.3341` n `240`; crypto_major avg `0.5414` n `8`; equity avg `0.0384` n `198`; fx avg `0.0268` n `6`; index avg `0.009` n `27`; metal avg `0.0032` n `21`; unknown avg `445.8756` n `1188`
- 24h: commodity avg `0.0847` n `13`; crypto_alt avg `-0.1` n `240`; crypto_major avg `0.7313` n `8`; equity avg `-0.3402` n `198`; fx avg `-0.0096` n `6`; index avg `-0.0474` n `27`; metal avg `0.0846` n `21`; unknown avg `476.444` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
