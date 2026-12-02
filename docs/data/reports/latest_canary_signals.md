# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T17:07:38.164345+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0028` n `13`; crypto_alt avg `-0.0312` n `240`; crypto_major avg `-0.2312` n `8`; equity avg `0.1604` n `168`; fx avg `0.0016` n `6`; index avg `-0.0004` n `27`; metal avg `0.0111` n `21`; unknown avg `0.1057` n `1253`
- 1h: commodity avg `-0.0626` n `13`; crypto_alt avg `0.4246` n `240`; crypto_major avg `0.096` n `8`; equity avg `0.0698` n `168`; fx avg `-0.0129` n `6`; index avg `-0.0` n `27`; metal avg `-0.055` n `21`; unknown avg `4.3283` n `1239`
- 4h: commodity avg `-0.2358` n `13`; crypto_alt avg `0.2747` n `240`; crypto_major avg `-0.0509` n `8`; equity avg `1.2203` n `168`; fx avg `-0.0843` n `6`; index avg `0.0479` n `27`; metal avg `0.3772` n `21`; unknown avg `1.3796` n `1237`
- 24h: commodity avg `0.0434` n `13`; crypto_alt avg `-0.4182` n `240`; crypto_major avg `-1.0605` n `8`; equity avg `-0.3252` n `168`; fx avg `-0.0104` n `6`; index avg `-0.0035` n `27`; metal avg `0.6469` n `21`; unknown avg `4.0464` n `1100`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.063`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0558`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.053`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0507`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0477`, n `668`, weak_sample_signal
