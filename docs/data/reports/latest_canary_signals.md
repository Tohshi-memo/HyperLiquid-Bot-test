# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T07:37:40.587091+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.752` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.5373` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.4157` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0356` n `13`; crypto_alt avg `-0.198` n `240`; crypto_major avg `0.1917` n `8`; equity avg `0.0595` n `169`; fx avg `0.0027` n `6`; index avg `0.0112` n `27`; metal avg `-0.0123` n `21`; unknown avg `12.8824` n `1280`
- 1h: commodity avg `-0.1427` n `13`; crypto_alt avg `-0.2976` n `240`; crypto_major avg `-0.3008` n `8`; equity avg `0.1155` n `169`; fx avg `-0.0521` n `6`; index avg `0.0299` n `27`; metal avg `0.0981` n `21`; unknown avg `12.7167` n `1264`
- 4h: commodity avg `0.1459` n `13`; crypto_alt avg `-0.9013` n `240`; crypto_major avg `-1.3415` n `8`; equity avg `0.4105` n `169`; fx avg `0.0117` n `6`; index avg `0.0742` n `27`; metal avg `0.1958` n `21`; unknown avg `7.1951` n `1209`
- 24h: commodity avg `-0.3191` n `13`; crypto_alt avg `-5.1158` n `240`; crypto_major avg `-5.3342` n `8`; equity avg `-1.4669` n `169`; fx avg `0.0848` n `6`; index avg `-0.1782` n `27`; metal avg `-0.1554` n `21`; unknown avg `260.7868` n `965`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1557`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1377`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1266`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
