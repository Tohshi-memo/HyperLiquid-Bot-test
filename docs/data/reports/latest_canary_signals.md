# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T04:22:26.837613+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.08` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-1.816` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.1754` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.013` n `13`; crypto_alt avg `0.2388` n `240`; crypto_major avg `0.3554` n `8`; equity avg `-0.0036` n `169`; fx avg `-0.0096` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0072` n `21`; unknown avg `0.1795` n `1258`
- 1h: commodity avg `-0.0707` n `13`; crypto_alt avg `0.3864` n `240`; crypto_major avg `0.34` n `8`; equity avg `0.0714` n `169`; fx avg `-0.0334` n `6`; index avg `-0.0029` n `27`; metal avg `-0.0144` n `21`; unknown avg `3.9515` n `1242`
- 4h: commodity avg `-0.1048` n `13`; crypto_alt avg `0.6223` n `240`; crypto_major avg `-1.0901` n `8`; equity avg `0.7259` n `169`; fx avg `0.0178` n `6`; index avg `0.0853` n `27`; metal avg `0.1083` n `21`; unknown avg `24.8969` n `1244`
- 24h: commodity avg `-0.8195` n `13`; crypto_alt avg `-11.3143` n `240`; crypto_major avg `-11.719` n `8`; equity avg `-1.9379` n `169`; fx avg `0.0554` n `6`; index avg `-0.1967` n `27`; metal avg `0.7588` n `21`; unknown avg `-0.7868` n `1013`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1023`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
