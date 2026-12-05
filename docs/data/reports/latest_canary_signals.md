# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T07:07:30.361755+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.4602` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.3925` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `1.9187` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0106` n `13`; crypto_alt avg `-0.2644` n `240`; crypto_major avg `-0.0742` n `8`; equity avg `-0.0331` n `169`; fx avg `-0.0006` n `6`; index avg `-0.0044` n `27`; metal avg `-0.0141` n `21`; unknown avg `0.041` n `1251`
- 1h: commodity avg `0.0215` n `13`; crypto_alt avg `-0.0988` n `240`; crypto_major avg `0.3013` n `8`; equity avg `0.0755` n `169`; fx avg `0.0004` n `6`; index avg `0.001` n `27`; metal avg `0.0047` n `21`; unknown avg `0.2672` n `1249`
- 4h: commodity avg `0.0484` n `13`; crypto_alt avg `1.9013` n `240`; crypto_major avg `2.4409` n `8`; equity avg `0.5222` n `169`; fx avg `-0.0316` n `6`; index avg `0.0269` n `27`; metal avg `-0.0193` n `21`; unknown avg `0.397` n `1220`
- 24h: commodity avg `-0.7457` n `13`; crypto_alt avg `-10.745` n `240`; crypto_major avg `-10.5264` n `8`; equity avg `-1.1106` n `169`; fx avg `0.0083` n `6`; index avg `-0.1223` n `27`; metal avg `1.2013` n `21`; unknown avg `-0.9199` n `1011`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
