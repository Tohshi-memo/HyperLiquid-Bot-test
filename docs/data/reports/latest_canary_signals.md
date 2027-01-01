# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T21:52:33.786446+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.1571` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.6862` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.6847` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-2.2409` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.17` - Polymarket crypto volume is unusually high.
- 1h_crypto_metal_divergence: score `-1.9538` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.9525` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_equity_divergence: score `-1.5887` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0848` n `13`; crypto_alt avg `-0.3731` n `240`; crypto_major avg `-0.5152` n `8`; equity avg `-0.0484` n `212`; fx avg `-0.0103` n `6`; index avg `-0.0064` n `27`; metal avg `-0.0125` n `21`; unknown avg `0.9425` n `1505`
- 1h: commodity avg `-0.0914` n `13`; crypto_alt avg `-1.663` n `240`; crypto_major avg `-1.9967` n `8`; equity avg `-0.408` n `212`; fx avg `-0.0122` n `6`; index avg `-0.0442` n `27`; metal avg `-0.0429` n `21`; unknown avg `2.0428` n `1285`
- 4h: commodity avg `0.413` n `13`; crypto_alt avg `-2.4474` n `240`; crypto_major avg `-2.7441` n `8`; equity avg `-0.5032` n `212`; fx avg `-0.0068` n `6`; index avg `-0.0579` n `27`; metal avg `-0.0594` n `21`; unknown avg `1.6554` n `1223`
- 24h: commodity avg `0.4041` n `13`; crypto_alt avg `-0.4741` n `240`; crypto_major avg `-1.5651` n `8`; equity avg `-0.3516` n `212`; fx avg `0.0301` n `6`; index avg `-0.0435` n `27`; metal avg `-0.1074` n `21`; unknown avg `0.8811` n `1074`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1344`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
