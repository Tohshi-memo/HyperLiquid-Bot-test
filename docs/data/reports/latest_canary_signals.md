# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T20:22:36.503111+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.2004` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.0471` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.0244` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.4056` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.5915` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-1.5653` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0316` n `13`; crypto_alt avg `-0.2604` n `240`; crypto_major avg `-0.2755` n `8`; equity avg `-0.0471` n `169`; fx avg `0.0017` n `6`; index avg `0.0045` n `27`; metal avg `-0.0185` n `21`; unknown avg `-0.2313` n `1257`
- 1h: commodity avg `-0.0965` n `13`; crypto_alt avg `-1.407` n `240`; crypto_major avg `-1.6562` n `8`; equity avg `-0.8543` n `169`; fx avg `-0.0012` n `6`; index avg `-0.0647` n `27`; metal avg `-0.0909` n `21`; unknown avg `-0.2589` n `1243`
- 4h: commodity avg `-0.0587` n `13`; crypto_alt avg `-2.4644` n `240`; crypto_major avg `-3.1058` n `8`; equity avg `-0.7002` n `169`; fx avg `-0.0215` n `6`; index avg `-0.0814` n `27`; metal avg `0.0946` n `21`; unknown avg `165.2501` n `1229`
- 24h: commodity avg `-0.8428` n `13`; crypto_alt avg `-4.6797` n `240`; crypto_major avg `-5.4679` n `8`; equity avg `-3.7658` n `169`; fx avg `0.0226` n `6`; index avg `-0.4655` n `27`; metal avg `0.1167` n `21`; unknown avg `11.1552` n `1091`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
