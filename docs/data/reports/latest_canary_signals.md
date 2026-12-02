# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T10:22:28.141875+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0092` n `13`; crypto_alt avg `0.1458` n `240`; crypto_major avg `-0.1226` n `8`; equity avg `-0.121` n `168`; fx avg `-0.0142` n `6`; index avg `-0.0031` n `27`; metal avg `-0.0392` n `21`; unknown avg `0.0154` n `1261`
- 1h: commodity avg `0.1615` n `13`; crypto_alt avg `-0.3666` n `240`; crypto_major avg `-0.601` n `8`; equity avg `-0.5539` n `168`; fx avg `0.0111` n `6`; index avg `-0.0454` n `27`; metal avg `-0.0606` n `21`; unknown avg `7.0235` n `1257`
- 4h: commodity avg `0.2264` n `13`; crypto_alt avg `0.1149` n `240`; crypto_major avg `-0.5239` n `8`; equity avg `-0.4175` n `168`; fx avg `0.0984` n `6`; index avg `-0.0297` n `27`; metal avg `0.143` n `21`; unknown avg `8.9334` n `1226`
- 24h: commodity avg `1.2411` n `13`; crypto_alt avg `-1.3072` n `240`; crypto_major avg `-1.8703` n `8`; equity avg `-0.6327` n `168`; fx avg `0.0126` n `6`; index avg `-0.0198` n `27`; metal avg `-0.1674` n `21`; unknown avg `186.4271` n `1108`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0652`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.063`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0518`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.05`, n `668`, weak_sample_signal
