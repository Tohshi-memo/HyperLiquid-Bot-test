# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T07:52:23.965367+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.036` n `13`; crypto_alt avg `0.0787` n `240`; crypto_major avg `0.2924` n `8`; equity avg `0.0531` n `168`; fx avg `-0.0187` n `6`; index avg `0.0034` n `27`; metal avg `0.0175` n `21`; unknown avg `0.1042` n `1265`
- 1h: commodity avg `-0.025` n `13`; crypto_alt avg `0.1678` n `240`; crypto_major avg `0.3122` n `8`; equity avg `-0.11` n `168`; fx avg `-0.0062` n `6`; index avg `-0.0156` n `27`; metal avg `-0.0578` n `21`; unknown avg `-0.057` n `1255`
- 4h: commodity avg `0.0778` n `13`; crypto_alt avg `0.4146` n `240`; crypto_major avg `0.5096` n `8`; equity avg `-0.3389` n `168`; fx avg `-0.0013` n `6`; index avg `-0.0439` n `27`; metal avg `0.2312` n `21`; unknown avg `4.6862` n `1222`
- 24h: commodity avg `1.0533` n `13`; crypto_alt avg `-0.833` n `240`; crypto_major avg `-0.5923` n `8`; equity avg `0.5237` n `168`; fx avg `-0.0162` n `6`; index avg `0.0595` n `27`; metal avg `-0.1498` n `21`; unknown avg `7.298` n `1102`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0542`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0507`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0481`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0459`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0429`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0406`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0396`, n `668`, weak_sample_signal
