# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T12:37:35.315153+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0425` n `13`; crypto_alt avg `0.0666` n `240`; crypto_major avg `-0.1819` n `8`; equity avg `0.0445` n `168`; fx avg `-0.0043` n `6`; index avg `-0.0026` n `27`; metal avg `-0.0519` n `21`; unknown avg `-0.0633` n `1265`
- 1h: commodity avg `0.0426` n `13`; crypto_alt avg `0.6238` n `240`; crypto_major avg `0.3982` n `8`; equity avg `0.5907` n `168`; fx avg `-0.0193` n `6`; index avg `0.0466` n `27`; metal avg `0.0263` n `21`; unknown avg `41.0539` n `1249`
- 4h: commodity avg `0.0938` n `13`; crypto_alt avg `0.1026` n `240`; crypto_major avg `-0.5959` n `8`; equity avg `0.3811` n `168`; fx avg `0.0453` n `6`; index avg `0.0403` n `27`; metal avg `0.0791` n `21`; unknown avg `250.6447` n `1203`
- 24h: commodity avg `1.1419` n `13`; crypto_alt avg `-0.6645` n `240`; crypto_major avg `-1.5311` n `8`; equity avg `-0.6746` n `168`; fx avg `0.0294` n `6`; index avg `-0.0051` n `27`; metal avg `-0.1275` n `21`; unknown avg `4.0143` n `1100`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0533`, n `668`, weak_sample_signal
