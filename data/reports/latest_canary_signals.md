# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T14:37:28.768508+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1832` n `13`; crypto_alt avg `-0.3379` n `240`; crypto_major avg `-0.5362` n `8`; equity avg `-0.5008` n `168`; fx avg `-0.0027` n `6`; index avg `-0.0346` n `27`; metal avg `-0.1198` n `21`; unknown avg `0.7155` n `1264`
- 1h: commodity avg `0.4109` n `13`; crypto_alt avg `-0.5873` n `240`; crypto_major avg `-0.4621` n `8`; equity avg `-0.6834` n `168`; fx avg `0.0026` n `6`; index avg `-0.0484` n `27`; metal avg `-0.1802` n `21`; unknown avg `166.7211` n `1260`
- 4h: commodity avg `0.8772` n `13`; crypto_alt avg `-0.7365` n `240`; crypto_major avg `-0.8706` n `8`; equity avg `-0.6411` n `168`; fx avg `-0.0683` n `6`; index avg `-0.0513` n `27`; metal avg `-0.2363` n `21`; unknown avg `1.0557` n `1250`
- 24h: commodity avg `0.8164` n `13`; crypto_alt avg `2.2422` n `240`; crypto_major avg `2.2439` n `8`; equity avg `1.1897` n `168`; fx avg `0.0386` n `6`; index avg `0.1123` n `27`; metal avg `0.132` n `21`; unknown avg `45.1375` n `1120`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0614`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0507`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0494`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0463`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0443`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0436`, n `668`, weak_sample_signal
