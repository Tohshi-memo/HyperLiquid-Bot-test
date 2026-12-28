# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T08:22:28.187776+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.63` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0408` n `13`; crypto_alt avg `-0.1223` n `240`; crypto_major avg `0.0523` n `8`; equity avg `0.0241` n `206`; fx avg `0.0023` n `6`; index avg `0.0057` n `27`; metal avg `0.0184` n `21`; unknown avg `0.4181` n `1306`
- 1h: commodity avg `0.0185` n `13`; crypto_alt avg `-0.2868` n `240`; crypto_major avg `0.0616` n `8`; equity avg `-0.0673` n `206`; fx avg `0.0265` n `6`; index avg `0.0077` n `27`; metal avg `-0.02` n `21`; unknown avg `4.5096` n `1212`
- 4h: commodity avg `-0.084` n `13`; crypto_alt avg `-0.9322` n `240`; crypto_major avg `-0.8507` n `8`; equity avg `-1.3498` n `206`; fx avg `0.0918` n `6`; index avg `-0.0611` n `27`; metal avg `-0.0048` n `21`; unknown avg `4.2002` n `1188`
- 24h: commodity avg `-0.4451` n `13`; crypto_alt avg `-3.7161` n `240`; crypto_major avg `-3.0449` n `8`; equity avg `-2.3708` n `206`; fx avg `0.0984` n `6`; index avg `-0.1579` n `27`; metal avg `-0.3945` n `21`; unknown avg `163.4942` n `1055`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1302`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1149`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1116`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
