# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T03:22:39.688806+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `3.7502` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `3.7412` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `3.1949` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `1.5053` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0142` n `13`; crypto_alt avg `0.6096` n `240`; crypto_major avg `0.7739` n `8`; equity avg `0.1618` n `169`; fx avg `0.0107` n `6`; index avg `0.0144` n `27`; metal avg `0.0105` n `21`; unknown avg `0.7067` n `1269`
- 1h: commodity avg `0.027` n `13`; crypto_alt avg `0.9157` n `240`; crypto_major avg `1.5321` n `8`; equity avg `0.378` n `169`; fx avg `0.0069` n `6`; index avg `0.0341` n `27`; metal avg `0.0268` n `21`; unknown avg `1.2539` n `1249`
- 4h: commodity avg `0.0558` n `13`; crypto_alt avg `1.9836` n `240`; crypto_major avg `3.797` n `8`; equity avg `0.6021` n `169`; fx avg `0.0075` n `6`; index avg `0.0233` n `27`; metal avg `0.0468` n `21`; unknown avg `2.4586` n `1237`
- 24h: commodity avg `0.0476` n `13`; crypto_alt avg `1.5061` n `240`; crypto_major avg `1.6681` n `8`; equity avg `0.1902` n `169`; fx avg `0.0168` n `6`; index avg `-0.0759` n `27`; metal avg `-0.0534` n `21`; unknown avg `251.3837` n `1042`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1257`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
