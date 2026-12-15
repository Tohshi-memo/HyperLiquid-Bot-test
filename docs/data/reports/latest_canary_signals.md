# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T05:52:27.724285+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.6077` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.5899` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.2412` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0356` n `13`; crypto_alt avg `-0.1639` n `240`; crypto_major avg `0.001` n `8`; equity avg `0.1163` n `169`; fx avg `0.0045` n `6`; index avg `0.0072` n `27`; metal avg `0.1222` n `21`; unknown avg `0.2211` n `1277`
- 1h: commodity avg `0.067` n `13`; crypto_alt avg `-0.3732` n `240`; crypto_major avg `-0.1398` n `8`; equity avg `0.4433` n `169`; fx avg `0.0043` n `6`; index avg `0.0816` n `27`; metal avg `0.1325` n `21`; unknown avg `56.1601` n `1253`
- 4h: commodity avg `0.1554` n `13`; crypto_alt avg `-0.3225` n `240`; crypto_major avg `-1.2042` n `8`; equity avg `0.4035` n `169`; fx avg `0.0856` n `6`; index avg `0.037` n `27`; metal avg `0.3857` n `21`; unknown avg `2.6446` n `1227`
- 24h: commodity avg `-0.3787` n `13`; crypto_alt avg `-4.494` n `240`; crypto_major avg `-4.3374` n `8`; equity avg `-1.1068` n `169`; fx avg `0.0889` n `6`; index avg `-0.1721` n `27`; metal avg `-0.1414` n `21`; unknown avg `259.2556` n `965`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1564`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1391`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1294`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1228`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
