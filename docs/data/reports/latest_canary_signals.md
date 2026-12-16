# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T15:37:42.327133+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.8237` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.4496` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.3067` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-2.2057` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.059` n `13`; crypto_alt avg `-0.3482` n `240`; crypto_major avg `-0.4729` n `8`; equity avg `-0.6629` n `169`; fx avg `-0.0062` n `6`; index avg `-0.0652` n `27`; metal avg `-0.0697` n `21`; unknown avg `2.5813` n `1281`
- 1h: commodity avg `-0.0152` n `13`; crypto_alt avg `-0.9336` n `240`; crypto_major avg `-0.9027` n `8`; equity avg `-0.9254` n `169`; fx avg `0.0013` n `6`; index avg `-0.0574` n `27`; metal avg `-0.1435` n `21`; unknown avg `0.2558` n `1267`
- 4h: commodity avg `0.3463` n `13`; crypto_alt avg `-1.3958` n `240`; crypto_major avg `-2.4774` n `8`; equity avg `-0.1707` n `169`; fx avg `-0.0076` n `6`; index avg `-0.0278` n `27`; metal avg `-0.2717` n `21`; unknown avg `0.0952` n `1250`
- 24h: commodity avg `0.4864` n `13`; crypto_alt avg `-0.9051` n `240`; crypto_major avg `-2.5969` n `8`; equity avg `0.866` n `169`; fx avg `0.0297` n `6`; index avg `0.0093` n `27`; metal avg `-0.5238` n `21`; unknown avg `44.7091` n `1148`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1421`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1182`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.064`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.061`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.06`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0556`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0518`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0458`, n `668`, weak_sample_signal
