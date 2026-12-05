# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T04:07:30.169956+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.11` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0501` n `13`; crypto_alt avg `0.157` n `240`; crypto_major avg `0.0744` n `8`; equity avg `-0.0388` n `169`; fx avg `-0.0197` n `6`; index avg `-0.0051` n `27`; metal avg `-0.003` n `21`; unknown avg `0.4679` n `1238`
- 1h: commodity avg `-0.0037` n `13`; crypto_alt avg `1.302` n `240`; crypto_major avg `1.1029` n `8`; equity avg `0.4112` n `169`; fx avg `-0.0254` n `6`; index avg `0.0332` n `27`; metal avg `0.01` n `21`; unknown avg `0.7937` n `1240`
- 4h: commodity avg `-0.079` n `13`; crypto_alt avg `1.1556` n `240`; crypto_major avg `-0.6076` n `8`; equity avg `0.7484` n `169`; fx avg `0.0514` n `6`; index avg `0.0743` n `27`; metal avg `0.1394` n `21`; unknown avg `43.7196` n `1250`
- 24h: commodity avg `-0.8139` n `13`; crypto_alt avg `-11.6541` n `240`; crypto_major avg `-12.2898` n `8`; equity avg `-1.9442` n `169`; fx avg `0.0838` n `6`; index avg `-0.1948` n `27`; metal avg `0.722` n `21`; unknown avg `0.971` n `1011`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
