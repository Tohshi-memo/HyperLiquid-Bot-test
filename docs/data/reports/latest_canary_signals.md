# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T18:22:31.612735+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.9406` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `-2.6526` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `2.6354` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_commodity_crypto_divergence: score `-2.6259` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_equity_divergence: score `-2.0707` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0661` n `13`; crypto_alt avg `-1.5153` n `240`; crypto_major avg `-1.5926` n `8`; equity avg `-0.3926` n `169`; fx avg `0.0105` n `6`; index avg `-0.0383` n `27`; metal avg `-0.0816` n `21`; unknown avg `406.1985` n `1265`
- 1h: commodity avg `-0.0437` n `13`; crypto_alt avg `-2.2855` n `240`; crypto_major avg `-2.6696` n `8`; equity avg `-0.5989` n `169`; fx avg `-0.0072` n `6`; index avg `-0.0342` n `27`; metal avg `-0.017` n `21`; unknown avg `129.9445` n `1247`
- 4h: commodity avg `0.2651` n `13`; crypto_alt avg `-1.9498` n `240`; crypto_major avg `-0.7407` n `8`; equity avg `2.1999` n `169`; fx avg `0.0124` n `6`; index avg `0.197` n `27`; metal avg `0.0202` n `21`; unknown avg `297.6423` n `1229`
- 24h: commodity avg `-0.2006` n `13`; crypto_alt avg `-4.715` n `240`; crypto_major avg `-7.2758` n `8`; equity avg `2.0761` n `169`; fx avg `-0.1813` n `6`; index avg `0.1701` n `27`; metal avg `0.4654` n `21`; unknown avg `165.1528` n `992`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0572`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0473`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0463`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0456`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0454`, n `668`, weak_sample_signal
