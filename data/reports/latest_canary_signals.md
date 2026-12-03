# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T06:22:27.545568+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-3.3995` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-2.9959` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.952` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.8081` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `1.1517` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0342` n `13`; crypto_alt avg `0.5373` n `240`; crypto_major avg `0.8099` n `8`; equity avg `0.5216` n `168`; fx avg `0.0242` n `6`; index avg `0.0537` n `27`; metal avg `0.1371` n `21`; unknown avg `1.0991` n `1261`
- 1h: commodity avg `-0.0137` n `13`; crypto_alt avg `-1.2349` n `240`; crypto_major avg `-1.1685` n `8`; equity avg `-0.1266` n `168`; fx avg `0.0227` n `6`; index avg `-0.0168` n `27`; metal avg `0.119` n `21`; unknown avg `0.2976` n `1227`
- 4h: commodity avg `-0.0898` n `13`; crypto_alt avg `-2.202` n `240`; crypto_major avg `-2.8979` n `8`; equity avg `0.5016` n `168`; fx avg `-0.0153` n `6`; index avg `0.0541` n `27`; metal avg `0.098` n `21`; unknown avg `-0.2348` n `1201`
- 24h: commodity avg `-0.2063` n `13`; crypto_alt avg `-2.3341` n `240`; crypto_major avg `-4.4372` n `8`; equity avg `2.6342` n `168`; fx avg `-0.1627` n `6`; index avg `0.2418` n `27`; metal avg `1.0303` n `21`; unknown avg `237.0043` n `964`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0586`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0554`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.049`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0464`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0462`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0445`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0422`, n `668`, weak_sample_signal
