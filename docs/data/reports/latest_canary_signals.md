# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T18:07:34.590978+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0085` n `13`; crypto_alt avg `-0.0522` n `240`; crypto_major avg `-0.0982` n `8`; equity avg `-0.182` n `168`; fx avg `0.0055` n `6`; index avg `-0.0105` n `27`; metal avg `0.0851` n `21`; unknown avg `1.5461` n `1253`
- 1h: commodity avg `0.0275` n `13`; crypto_alt avg `-0.3411` n `240`; crypto_major avg `-0.2367` n `8`; equity avg `0.2875` n `168`; fx avg `-0.0103` n `6`; index avg `0.0509` n `27`; metal avg `0.1448` n `21`; unknown avg `0.9987` n `1257`
- 4h: commodity avg `-0.0939` n `13`; crypto_alt avg `-0.3034` n `240`; crypto_major avg `-0.1453` n `8`; equity avg `1.2265` n `168`; fx avg `-0.0759` n `6`; index avg `0.0731` n `27`; metal avg `0.1144` n `21`; unknown avg `4.0646` n `1237`
- 24h: commodity avg `0.0859` n `13`; crypto_alt avg `-0.774` n `240`; crypto_major avg `-1.0026` n `8`; equity avg `-0.0658` n `168`; fx avg `-0.0436` n `6`; index avg `0.0275` n `27`; metal avg `0.8303` n `21`; unknown avg `3.4707` n `1098`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0538`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0521`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0518`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0461`, n `668`, weak_sample_signal
