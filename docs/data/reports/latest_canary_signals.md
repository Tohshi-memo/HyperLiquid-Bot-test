# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T12:52:31.826687+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-5.5354` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-5.51` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `5.5046` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-4.482` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_commodity_crypto_divergence: score `-2.7565` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `-2.7527` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `2.751` - Index perps are stronger than crypto majors; possible risk-on canary.
- polymarket_volume_spike: score `2.71` - Polymarket crypto volume is unusually high.
- 1h_crypto_equity_divergence: score `-2.2932` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0107` n `13`; crypto_alt avg `-1.0723` n `240`; crypto_major avg `-1.2189` n `8`; equity avg `-0.1656` n `169`; fx avg `-0.0015` n `6`; index avg `-0.0042` n `27`; metal avg `-0.0099` n `21`; unknown avg `0.286` n `1271`
- 1h: commodity avg `-0.0335` n `13`; crypto_alt avg `-2.0442` n `240`; crypto_major avg `-2.79` n `8`; equity avg `-0.4968` n `169`; fx avg `-0.0069` n `6`; index avg `-0.039` n `27`; metal avg `-0.0373` n `21`; unknown avg `180.5838` n `1241`
- 4h: commodity avg `-0.0432` n `13`; crypto_alt avg `-4.5449` n `240`; crypto_major avg `-5.5786` n `8`; equity avg `-1.0966` n `169`; fx avg `-0.0074` n `6`; index avg `-0.074` n `27`; metal avg `-0.0686` n `21`; unknown avg `219.2094` n `1207`
- 24h: commodity avg `-0.2319` n `13`; crypto_alt avg `-14.3686` n `240`; crypto_major avg `-15.0758` n `8`; equity avg `-2.6925` n `169`; fx avg `-0.0059` n `6`; index avg `-0.2606` n `27`; metal avg `0.8183` n `21`; unknown avg `188.9297` n `1071`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1063`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0986`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
