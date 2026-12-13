# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T19:52:27.792639+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0283` n `13`; crypto_alt avg `0.0282` n `240`; crypto_major avg `-0.0326` n `8`; equity avg `0.004` n `169`; fx avg `-0.0019` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0061` n `21`; unknown avg `-0.3831` n `1275`
- 1h: commodity avg `0.0678` n `13`; crypto_alt avg `-0.0364` n `240`; crypto_major avg `-0.0872` n `8`; equity avg `0.0075` n `169`; fx avg `-0.0021` n `6`; index avg `0.0027` n `27`; metal avg `0.0057` n `21`; unknown avg `0.4187` n `1247`
- 4h: commodity avg `0.009` n `13`; crypto_alt avg `0.0262` n `240`; crypto_major avg `0.1432` n `8`; equity avg `0.0401` n `169`; fx avg `0.0044` n `6`; index avg `0.0099` n `27`; metal avg `0.0094` n `21`; unknown avg `0.775` n `1193`
- 24h: commodity avg `0.0467` n `13`; crypto_alt avg `0.2189` n `240`; crypto_major avg `0.9026` n `8`; equity avg `0.209` n `169`; fx avg `0.0074` n `6`; index avg `0.0289` n `27`; metal avg `0.0392` n `21`; unknown avg `0.4898` n `1042`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1458`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1451`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1287`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
