# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T16:37:26.641420+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.1907` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.3813` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.3439` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.9711` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0821` n `13`; crypto_alt avg `-0.5408` n `240`; crypto_major avg `-0.4516` n `8`; equity avg `0.0894` n `169`; fx avg `-0.0019` n `6`; index avg `0.011` n `27`; metal avg `-0.0484` n `21`; unknown avg `0.2134` n `1265`
- 1h: commodity avg `0.1471` n `13`; crypto_alt avg `-0.7988` n `240`; crypto_major avg `-0.5008` n `8`; equity avg `0.9498` n `169`; fx avg `0.0246` n `6`; index avg `0.0574` n `27`; metal avg `0.0575` n `21`; unknown avg `2.9223` n `1243`
- 4h: commodity avg `0.0168` n `13`; crypto_alt avg `-2.7188` n `240`; crypto_major avg `-2.3645` n `8`; equity avg `-0.3934` n `169`; fx avg `0.0492` n `6`; index avg `-0.0206` n `27`; metal avg `0.8262` n `21`; unknown avg `5.3597` n `1235`
- 24h: commodity avg `-0.8984` n `13`; crypto_alt avg `-4.7855` n `240`; crypto_major avg `-5.1628` n `8`; equity avg `-3.2935` n `169`; fx avg `0.0116` n `6`; index avg `-0.3809` n `27`; metal avg `-0.0111` n `21`; unknown avg `155.511` n `1099`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1149`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
