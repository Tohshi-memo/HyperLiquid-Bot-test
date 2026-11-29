# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T22:52:23.716979+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.4701` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.3456` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.3201` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-1.5601` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0703` n `13`; crypto_alt avg `-0.1973` n `239`; crypto_major avg `-0.2614` n `8`; equity avg `-0.052` n `168`; fx avg `-0.0128` n `6`; index avg `-0.0119` n `27`; metal avg `-0.0004` n `21`; unknown avg `18.8823` n `1251`
- 1h: commodity avg `0.0509` n `13`; crypto_alt avg `-0.4984` n `239`; crypto_major avg `-0.4714` n `8`; equity avg `-0.3724` n `168`; fx avg `0.0091` n `6`; index avg `-0.0278` n `27`; metal avg `-0.0162` n `21`; unknown avg `44.4651` n `1209`
- 4h: commodity avg `0.0226` n `13`; crypto_alt avg `-2.2495` n `239`; crypto_major avg `-2.4475` n `8`; equity avg `-0.8874` n `168`; fx avg `0.0133` n `6`; index avg `-0.1019` n `27`; metal avg `-0.1274` n `20`; unknown avg `66.5765` n `1165`
- 24h: commodity avg `-0.0976` n `13`; crypto_alt avg `-0.9095` n `239`; crypto_major avg `-0.3389` n `8`; equity avg `0.8865` n `168`; fx avg `0.0338` n `6`; index avg `0.1079` n `27`; metal avg `-0.0616` n `20`; unknown avg `129.1003` n `998`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1506`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.147`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1212`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0633`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0632`, n `668`, weak_sample_signal
