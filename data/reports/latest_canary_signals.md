# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T16:22:28.278271+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.8886` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.8657` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.776` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0167` n `13`; crypto_alt avg `0.5366` n `240`; crypto_major avg `0.7454` n `8`; equity avg `0.1737` n `169`; fx avg `0.0067` n `6`; index avg `0.0467` n `27`; metal avg `0.0222` n `21`; unknown avg `2.4303` n `1257`
- 1h: commodity avg `0.0027` n `13`; crypto_alt avg `0.9421` n `240`; crypto_major avg `1.1608` n `8`; equity avg `0.1774` n `169`; fx avg `0.0064` n `6`; index avg `0.0586` n `27`; metal avg `0.0241` n `21`; unknown avg `22.775` n `1243`
- 4h: commodity avg `0.0637` n `13`; crypto_alt avg `2.2405` n `240`; crypto_major avg `2.9523` n `8`; equity avg `1.1763` n `169`; fx avg `0.0134` n `6`; index avg `0.1874` n `27`; metal avg `0.0866` n `21`; unknown avg `170.7937` n `1245`
- 24h: commodity avg `0.1656` n `13`; crypto_alt avg `10.2365` n `240`; crypto_major avg `11.2682` n `8`; equity avg `2.6404` n `169`; fx avg `0.0409` n `6`; index avg `0.2223` n `27`; metal avg `0.1662` n `21`; unknown avg `74.3887` n `1081`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1515`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1309`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1069`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
