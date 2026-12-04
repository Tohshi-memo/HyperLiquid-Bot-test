# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T05:52:26.868568+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `2.5591` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.5764` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0199` n `13`; crypto_alt avg `-0.0922` n `240`; crypto_major avg `0.0973` n `8`; equity avg `-0.2162` n `169`; fx avg `-0.0089` n `6`; index avg `-0.0285` n `27`; metal avg `-0.1066` n `21`; unknown avg `3.7863` n `1267`
- 1h: commodity avg `-0.0179` n `13`; crypto_alt avg `-0.3256` n `240`; crypto_major avg `-0.2692` n `8`; equity avg `-1.2092` n `169`; fx avg `0.0107` n `6`; index avg `-0.1349` n `27`; metal avg `-0.3151` n `21`; unknown avg `0.3325` n `1253`
- 4h: commodity avg `-0.2696` n `13`; crypto_alt avg `-1.4096` n `240`; crypto_major avg `-2.1093` n `8`; equity avg `-4.6684` n `169`; fx avg `-0.0188` n `6`; index avg `-0.5329` n `27`; metal avg `-0.9259` n `21`; unknown avg `338.0868` n `1239`
- 24h: commodity avg `-0.3866` n `13`; crypto_alt avg `-2.0961` n `240`; crypto_major avg `-3.2754` n `8`; equity avg `-2.2819` n `169`; fx avg `-0.0682` n `6`; index avg `-0.3898` n `27`; metal avg `-0.7156` n `21`; unknown avg `466.2539` n `1012`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0702`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0663`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
