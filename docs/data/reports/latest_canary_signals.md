# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T13:07:31.223450+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-6.2753` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-6.2263` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `6.2039` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-4.9564` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_commodity_crypto_divergence: score `-3.5131` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `-3.4782` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `3.453` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_equity_divergence: score `-2.7065` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.67` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0039` n `13`; crypto_alt avg `-1.1918` n `240`; crypto_major avg `-1.2198` n `8`; equity avg `-0.3499` n `169`; fx avg `-0.0074` n `6`; index avg `-0.0465` n `27`; metal avg `-0.0269` n `21`; unknown avg `0.5098` n `1251`
- 1h: commodity avg `-0.0225` n `13`; crypto_alt avg `-3.2232` n `240`; crypto_major avg `-3.5356` n `8`; equity avg `-0.8291` n `169`; fx avg `-0.0127` n `6`; index avg `-0.0826` n `27`; metal avg `-0.0574` n `21`; unknown avg `-0.2622` n `1247`
- 4h: commodity avg `-0.0439` n `13`; crypto_alt avg `-5.3737` n `240`; crypto_major avg `-6.3192` n `8`; equity avg `-1.3628` n `169`; fx avg `-0.0258` n `6`; index avg `-0.1153` n `27`; metal avg `-0.0929` n `21`; unknown avg `177.9582` n `1207`
- 24h: commodity avg `-0.2255` n `13`; crypto_alt avg `-15.0277` n `240`; crypto_major avg `-15.9694` n `8`; equity avg `-2.9219` n `169`; fx avg `0.0061` n `6`; index avg `-0.2825` n `27`; metal avg `0.8719` n `21`; unknown avg `189.0806` n `1067`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1208`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
