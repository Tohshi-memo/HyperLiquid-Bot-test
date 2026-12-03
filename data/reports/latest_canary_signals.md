# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T12:52:29.838133+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-5.6506` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-5.1407` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `5.12` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-3.45` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_commodity_crypto_divergence: score `-2.2943` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `-2.1746` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `2.117` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0111` n `13`; crypto_alt avg `-0.2336` n `240`; crypto_major avg `-0.3389` n `8`; equity avg `-0.1672` n `168`; fx avg `-0.0024` n `6`; index avg `-0.0152` n `27`; metal avg `0.0603` n `21`; unknown avg `0.4108` n `1267`
- 1h: commodity avg `0.107` n `13`; crypto_alt avg `-1.4416` n `240`; crypto_major avg `-2.1873` n `8`; equity avg `-0.9257` n `168`; fx avg `-0.0278` n `6`; index avg `-0.0703` n `27`; metal avg `-0.0127` n `21`; unknown avg `0.6069` n `1239`
- 4h: commodity avg `-0.1249` n `13`; crypto_alt avg `-3.2836` n `240`; crypto_major avg `-5.2656` n `8`; equity avg `-1.8156` n `168`; fx avg `-0.0027` n `6`; index avg `-0.1456` n `27`; metal avg `0.385` n `21`; unknown avg `226.2243` n `1111`
- 24h: commodity avg `-0.5752` n `13`; crypto_alt avg `-6.3778` n `240`; crypto_major avg `-10.2131` n `8`; equity avg `0.1017` n `168`; fx avg `-0.2756` n `6`; index avg `-0.0448` n `27`; metal avg `0.9504` n `21`; unknown avg `265.2392` n `1003`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.053`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0525`, n `668`, weak_sample_signal
