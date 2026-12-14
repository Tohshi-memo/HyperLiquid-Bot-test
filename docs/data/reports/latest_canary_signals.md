# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T22:52:38.357516+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.7998` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.7989` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.5903` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `2.0387` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-2.0334` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `-1.6596` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_equity_divergence: score `-1.5491` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.014` n `13`; crypto_alt avg `-0.5094` n `240`; crypto_major avg `-0.8568` n `8`; equity avg `-0.2197` n `169`; fx avg `-0.0033` n `6`; index avg `-0.009` n `27`; metal avg `-0.0216` n `21`; unknown avg `0.5002` n `1277`
- 1h: commodity avg `-0.072` n `13`; crypto_alt avg `-1.4298` n `240`; crypto_major avg `-2.0632` n `8`; equity avg `-0.4036` n `169`; fx avg `-0.0064` n `6`; index avg `-0.0245` n `27`; metal avg `-0.0298` n `21`; unknown avg `-0.0907` n `1257`
- 4h: commodity avg `-0.3259` n `13`; crypto_alt avg `-2.3642` n `240`; crypto_major avg `-2.9162` n `8`; equity avg `-1.3671` n `169`; fx avg `-0.0024` n `6`; index avg `-0.1164` n `27`; metal avg `-0.1173` n `21`; unknown avg `0.4344` n `1207`
- 24h: commodity avg `-0.1794` n `13`; crypto_alt avg `-3.4652` n `240`; crypto_major avg `-4.1808` n `8`; equity avg `-2.3832` n `169`; fx avg `-0.1571` n `6`; index avg `-0.1957` n `27`; metal avg `-0.9372` n `21`; unknown avg `0.4924` n `987`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.143`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1254`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1205`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1153`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1032`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal
