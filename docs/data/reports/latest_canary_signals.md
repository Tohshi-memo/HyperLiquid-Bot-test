# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T15:52:26.257130+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.1232` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.0996` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.0993` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.6576` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.19` - Polymarket crypto volume is unusually high.
- 1h_crypto_metal_divergence: score `-1.6862` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.6593` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0111` n `13`; crypto_alt avg `-0.3208` n `240`; crypto_major avg `-0.5578` n `8`; equity avg `-0.1057` n `169`; fx avg `0.0014` n `6`; index avg `-0.0124` n `27`; metal avg `-0.0059` n `21`; unknown avg `38.7009` n `1269`
- 1h: commodity avg `-0.0312` n `13`; crypto_alt avg `-1.3554` n `240`; crypto_major avg `-1.7075` n `8`; equity avg `-0.4482` n `169`; fx avg `0.0258` n `6`; index avg `-0.0482` n `27`; metal avg `-0.0213` n `21`; unknown avg `4.5239` n `1245`
- 4h: commodity avg `-0.0464` n `13`; crypto_alt avg `-2.3604` n `240`; crypto_major avg `-3.146` n `8`; equity avg `-0.4884` n `169`; fx avg `0.0137` n `6`; index avg `-0.0467` n `27`; metal avg `-0.0228` n `21`; unknown avg `181.9815` n `1233`
- 24h: commodity avg `-0.027` n `13`; crypto_alt avg `-12.8492` n `240`; crypto_major avg `-13.9539` n `8`; equity avg `-1.6019` n `169`; fx avg `-0.0088` n `6`; index avg `-0.1912` n `27`; metal avg `0.114` n `21`; unknown avg `188.9474` n `1065`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1057`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0878`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
