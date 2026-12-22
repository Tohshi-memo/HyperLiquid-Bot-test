# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T13:52:55.549561+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0846` n `13`; crypto_alt avg `-0.244` n `240`; crypto_major avg `-0.0538` n `8`; equity avg `-0.0474` n `188`; fx avg `0.002` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0199` n `21`; unknown avg `-0.0382` n `1366`
- 1h: commodity avg `0.3348` n `13`; crypto_alt avg `-0.2993` n `240`; crypto_major avg `-0.1856` n `8`; equity avg `-0.2273` n `188`; fx avg `0.0336` n `6`; index avg `-0.0094` n `27`; metal avg `0.0216` n `21`; unknown avg `-0.1124` n `1342`
- 4h: commodity avg `0.4442` n `13`; crypto_alt avg `-1.1267` n `240`; crypto_major avg `-0.5497` n `8`; equity avg `-0.5594` n `188`; fx avg `0.0249` n `6`; index avg `-0.0669` n `27`; metal avg `-0.0939` n `21`; unknown avg `-0.2723` n `1226`
- 24h: commodity avg `0.9764` n `13`; crypto_alt avg `-1.4956` n `240`; crypto_major avg `-0.5888` n `8`; equity avg `-2.8365` n `187`; fx avg `0.0694` n `6`; index avg `-0.2392` n `27`; metal avg `-0.4164` n `21`; unknown avg `0.4971` n `994`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0658`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0576`, n `668`, weak_sample_signal
