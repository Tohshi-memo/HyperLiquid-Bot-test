# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T12:52:42.120675+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `4.1633` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `4.1303` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `3.5182` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `2.7041` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `2.6521` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_equity_divergence: score `2.4353` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0738` n `13`; crypto_alt avg `0.4574` n `240`; crypto_major avg `0.2362` n `8`; equity avg `-0.0175` n `169`; fx avg `0.0062` n `6`; index avg `0.0174` n `27`; metal avg `-0.0052` n `21`; unknown avg `0.0388` n `1271`
- 1h: commodity avg `0.0615` n `13`; crypto_alt avg `2.0276` n `240`; crypto_major avg `2.7136` n `8`; equity avg `0.2783` n `169`; fx avg `0.0113` n `6`; index avg `0.0433` n `27`; metal avg `0.0095` n `21`; unknown avg `18.988` n `1245`
- 4h: commodity avg `0.0734` n `13`; crypto_alt avg `3.6186` n `240`; crypto_major avg `4.2037` n `8`; equity avg `0.6855` n `169`; fx avg `-0.0206` n `6`; index avg `0.0825` n `27`; metal avg `0.0404` n `21`; unknown avg `10.1969` n `1185`
- 24h: commodity avg `0.1579` n `13`; crypto_alt avg `8.8881` n `240`; crypto_major avg `10.0578` n `8`; equity avg `1.6333` n `169`; fx avg `0.0603` n `6`; index avg `0.0555` n `27`; metal avg `0.1079` n `21`; unknown avg `71.5195` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1405`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1103`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
