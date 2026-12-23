# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T03:22:41.801075+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.7732` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.7437` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- polymarket_volume_spike: score `2.74` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-2.7307` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.7965` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0086` n `13`; crypto_alt avg `-0.1132` n `240`; crypto_major avg `-0.3603` n `8`; equity avg `0.0156` n `188`; fx avg `-0.0087` n `6`; index avg `0.0091` n `27`; metal avg `-0.0451` n `21`; unknown avg `0.1656` n `1370`
- 1h: commodity avg `0.047` n `13`; crypto_alt avg `-0.0805` n `240`; crypto_major avg `0.0883` n `8`; equity avg `0.1134` n `188`; fx avg `-0.0238` n `6`; index avg `0.0118` n `27`; metal avg `-0.1014` n `21`; unknown avg `0.0858` n `1348`
- 4h: commodity avg `-0.0946` n `13`; crypto_alt avg `-2.1257` n `240`; crypto_major avg `-2.8253` n `8`; equity avg `-1.0288` n `188`; fx avg `-0.0214` n `6`; index avg `-0.0521` n `27`; metal avg `-0.0816` n `21`; unknown avg `0.6571` n `1338`
- 24h: commodity avg `0.589` n `13`; crypto_alt avg `0.3839` n `240`; crypto_major avg `1.4176` n `8`; equity avg `-2.5397` n `188`; fx avg `0.033` n `6`; index avg `-0.1847` n `27`; metal avg `-0.2218` n `21`; unknown avg `3.3931` n `1020`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0698`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0549`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0491`, n `668`, weak_sample_signal
