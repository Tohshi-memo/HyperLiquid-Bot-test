# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T18:07:29.957617+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.3708` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.0485` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.9993` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.2522` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0325` n `13`; crypto_alt avg `-0.3957` n `240`; crypto_major avg `-0.3144` n `8`; equity avg `-0.4219` n `169`; fx avg `-0.0052` n `6`; index avg `-0.0512` n `27`; metal avg `-0.0384` n `21`; unknown avg `48.3581` n `1245`
- 1h: commodity avg `0.001` n `13`; crypto_alt avg `-0.8025` n `240`; crypto_major avg `-0.6601` n `8`; equity avg `-0.5291` n `169`; fx avg `-0.0258` n `6`; index avg `-0.0785` n `27`; metal avg `-0.0453` n `21`; unknown avg `7.6867` n `1251`
- 4h: commodity avg `-0.0509` n `13`; crypto_alt avg `-2.9556` n `240`; crypto_major avg `-3.0994` n `8`; equity avg `-0.8472` n `169`; fx avg `0.0198` n `6`; index avg `-0.1001` n `27`; metal avg `0.2714` n `21`; unknown avg `23.4881` n `1233`
- 24h: commodity avg `-1.0122` n `13`; crypto_alt avg `-4.0777` n `240`; crypto_major avg `-4.2905` n `8`; equity avg `-3.6766` n `169`; fx avg `0.0162` n `6`; index avg `-0.4659` n `27`; metal avg `-0.0004` n `21`; unknown avg `300.6663` n `1089`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
