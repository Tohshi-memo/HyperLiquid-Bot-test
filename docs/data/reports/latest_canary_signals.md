# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T08:52:37.022904+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0012` n `13`; crypto_alt avg `-0.2743` n `240`; crypto_major avg `-0.3906` n `8`; equity avg `-0.1781` n `168`; fx avg `0.0021` n `6`; index avg `-0.0237` n `27`; metal avg `-0.0585` n `21`; unknown avg `0.3413` n `1267`
- 1h: commodity avg `0.1081` n `13`; crypto_alt avg `0.2331` n `240`; crypto_major avg `-0.0232` n `8`; equity avg `0.0115` n `168`; fx avg `0.0427` n `6`; index avg `-0.0106` n `27`; metal avg `0.0847` n `21`; unknown avg `9.3151` n `1235`
- 4h: commodity avg `0.204` n `13`; crypto_alt avg `0.1899` n `240`; crypto_major avg `-0.0024` n `8`; equity avg `-0.3038` n `168`; fx avg `0.0713` n `6`; index avg `-0.0435` n `27`; metal avg `0.0928` n `21`; unknown avg `9.3683` n `1210`
- 24h: commodity avg `1.0938` n `13`; crypto_alt avg `-0.4738` n `240`; crypto_major avg `-0.7441` n `8`; equity avg `0.4381` n `168`; fx avg `-0.0129` n `6`; index avg `0.038` n `27`; metal avg `-0.1023` n `21`; unknown avg `184.3875` n `1106`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0586`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0559`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0552`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0533`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0532`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0494`, n `668`, weak_sample_signal
