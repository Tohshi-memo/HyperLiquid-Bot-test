# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T18:37:42.567675+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.8008` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.627` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.7798` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0448` n `13`; crypto_alt avg `0.0684` n `240`; crypto_major avg `-0.0698` n `8`; equity avg `0.0444` n `170`; fx avg `-0.0018` n `6`; index avg `0.006` n `27`; metal avg `-0.004` n `21`; unknown avg `0.1385` n `1281`
- 1h: commodity avg `0.0374` n `13`; crypto_alt avg `0.3179` n `240`; crypto_major avg `0.4579` n `8`; equity avg `0.1014` n `170`; fx avg `0.0028` n `6`; index avg `-0.0013` n `27`; metal avg `0.0787` n `21`; unknown avg `-0.1057` n `1259`
- 4h: commodity avg `0.073` n `13`; crypto_alt avg `2.3074` n `240`; crypto_major avg `2.8738` n `8`; equity avg `1.094` n `170`; fx avg `-0.0565` n `6`; index avg `0.1767` n `27`; metal avg `0.2468` n `21`; unknown avg `29.8849` n `1245`
- 24h: commodity avg `0.1849` n `13`; crypto_alt avg `0.274` n `240`; crypto_major avg `-0.244` n `8`; equity avg `0.8227` n `170`; fx avg `-0.0261` n `6`; index avg `0.0923` n `27`; metal avg `-0.2194` n `21`; unknown avg `-1.6371` n `1109`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1075`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
