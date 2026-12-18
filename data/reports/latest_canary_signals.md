# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T18:07:31.818214+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `3.3251` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `3.0851` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.026` n `13`; crypto_alt avg `0.1566` n `240`; crypto_major avg `0.0647` n `8`; equity avg `0.0921` n `170`; fx avg `-0.0004` n `6`; index avg `0.0067` n `27`; metal avg `0.0585` n `21`; unknown avg `0.1305` n `1259`
- 1h: commodity avg `0.0621` n `13`; crypto_alt avg `0.4233` n `240`; crypto_major avg `0.3832` n `8`; equity avg `-0.1372` n `170`; fx avg `-0.0137` n `6`; index avg `-0.0345` n `27`; metal avg `0.0986` n `21`; unknown avg `0.1867` n `1259`
- 4h: commodity avg `0.0565` n `13`; crypto_alt avg `2.6514` n `240`; crypto_major avg `3.3816` n `8`; equity avg `1.9964` n `170`; fx avg `-0.0865` n `6`; index avg `0.1802` n `27`; metal avg `0.2965` n `21`; unknown avg `31.5351` n `1245`
- 24h: commodity avg `0.1003` n `13`; crypto_alt avg `0.24` n `240`; crypto_major avg `-0.7275` n `8`; equity avg `0.6926` n `170`; fx avg `-0.0321` n `6`; index avg `0.0735` n `27`; metal avg `-0.276` n `21`; unknown avg `-1.8044` n `1107`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1217`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
