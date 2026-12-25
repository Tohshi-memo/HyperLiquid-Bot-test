# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T14:37:34.924447+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.1022` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-1.8745` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.8362` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.6633` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0157` n `13`; crypto_alt avg `-0.3373` n `240`; crypto_major avg `-0.4825` n `8`; equity avg `-0.0346` n `198`; fx avg `0.0028` n `6`; index avg `-0.0019` n `27`; metal avg `0.0063` n `21`; unknown avg `3.0153` n `1372`
- 1h: commodity avg `0.0181` n `13`; crypto_alt avg `-0.3051` n `240`; crypto_major avg `-0.2561` n `8`; equity avg `-0.0727` n `198`; fx avg `-0.0081` n `6`; index avg `-0.0117` n `27`; metal avg `0.0132` n `21`; unknown avg `0.1484` n `1348`
- 4h: commodity avg `0.2459` n `13`; crypto_alt avg `-1.7014` n `240`; crypto_major avg `-1.8563` n `8`; equity avg `-0.193` n `198`; fx avg `-0.0304` n `6`; index avg `-0.0201` n `27`; metal avg `0.0182` n `21`; unknown avg `3.1336` n `1336`
- 24h: commodity avg `0.0745` n `13`; crypto_alt avg `0.0397` n `240`; crypto_major avg `0.8751` n `8`; equity avg `-0.3051` n `198`; fx avg `-0.0435` n `6`; index avg `-0.083` n `27`; metal avg `0.0764` n `21`; unknown avg `4.2166` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1099`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0686`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0567`, n `668`, weak_sample_signal
