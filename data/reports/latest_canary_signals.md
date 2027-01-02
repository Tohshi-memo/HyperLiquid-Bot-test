# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T00:37:25.279302+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.69` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-4.6294` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-3.8854` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.83` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.8261` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0251` n `13`; crypto_alt avg `-0.4048` n `240`; crypto_major avg `-0.3661` n `8`; equity avg `-0.003` n `212`; fx avg `-0.0041` n `6`; index avg `-0.0153` n `27`; metal avg `-0.0219` n `21`; unknown avg `-0.2058` n `1507`
- 1h: commodity avg `0.0194` n `13`; crypto_alt avg `-1.1827` n `240`; crypto_major avg `-1.0363` n `8`; equity avg `-0.3464` n `212`; fx avg `-0.01` n `6`; index avg `-0.0479` n `27`; metal avg `-0.0809` n `21`; unknown avg `0.3917` n `1455`
- 4h: commodity avg `0.6062` n `13`; crypto_alt avg `-3.9648` n `240`; crypto_major avg `-4.0232` n `8`; equity avg `-1.1971` n `212`; fx avg `-0.0238` n `6`; index avg `-0.1932` n `27`; metal avg `-0.1378` n `21`; unknown avg `0.8784` n `1229`
- 24h: commodity avg `0.9035` n `13`; crypto_alt avg `-2.8472` n `240`; crypto_major avg `-3.5314` n `8`; equity avg `-1.034` n `212`; fx avg `-0.0157` n `6`; index avg `-0.1785` n `27`; metal avg `-0.1615` n `21`; unknown avg `1.6909` n `1129`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1273`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1251`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1244`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1239`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1239`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
