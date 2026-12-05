# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T12:22:31.798244+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.9892` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.9434` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-3.9372` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-3.3409` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.75` - Polymarket crypto volume is unusually high.
- 1h_index_leads_crypto: score `1.7281` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-1.7022` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `-1.5716` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0038` n `13`; crypto_alt avg `-0.5574` n `240`; crypto_major avg `-0.7385` n `8`; equity avg `-0.0801` n `169`; fx avg `-0.0019` n `6`; index avg `-0.009` n `27`; metal avg `-0.0123` n `21`; unknown avg `0.1603` n `1259`
- 1h: commodity avg `-0.0222` n `13`; crypto_alt avg `-1.3313` n `240`; crypto_major avg `-1.7432` n `8`; equity avg `-0.1716` n `169`; fx avg `-0.0009` n `6`; index avg `-0.0151` n `27`; metal avg `-0.041` n `21`; unknown avg `165.2388` n `1241`
- 4h: commodity avg `0.0063` n `13`; crypto_alt avg `-3.1842` n `240`; crypto_major avg `-3.9829` n `8`; equity avg `-0.642` n `169`; fx avg `-0.012` n `6`; index avg `-0.0395` n `27`; metal avg `-0.0457` n `21`; unknown avg `178.931` n `1205`
- 24h: commodity avg `-0.1812` n `13`; crypto_alt avg `-13.0368` n `240`; crypto_major avg `-13.8403` n `8`; equity avg `-2.3558` n `169`; fx avg `-0.0021` n `6`; index avg `-0.2269` n `27`; metal avg `0.9031` n `21`; unknown avg `192.9104` n `1069`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
