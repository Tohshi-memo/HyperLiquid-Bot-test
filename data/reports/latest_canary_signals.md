# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T11:22:29.851823+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.56` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-2.4261` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.3946` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.3928` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.9413` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.6825` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-1.6663` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0003` n `13`; crypto_alt avg `-0.0879` n `240`; crypto_major avg `-0.0904` n `8`; equity avg `0.0663` n `169`; fx avg `-0.0035` n `6`; index avg `0.0065` n `27`; metal avg `0.0107` n `21`; unknown avg `0.0813` n `1269`
- 1h: commodity avg `-0.01` n `13`; crypto_alt avg `-1.0517` n `240`; crypto_major avg `-1.6859` n `8`; equity avg `-0.2072` n `169`; fx avg `-0.0014` n `6`; index avg `-0.0034` n `27`; metal avg `-0.0196` n `21`; unknown avg `163.252` n `1223`
- 4h: commodity avg `0.0148` n `13`; crypto_alt avg `-1.7668` n `240`; crypto_major avg `-2.4113` n `8`; equity avg `-0.47` n `169`; fx avg `-0.0256` n `6`; index avg `-0.0185` n `27`; metal avg `-0.0167` n `21`; unknown avg `171.2264` n `1187`
- 24h: commodity avg `-0.4158` n `13`; crypto_alt avg `-11.418` n `240`; crypto_major avg `-11.7596` n `8`; equity avg `-2.0433` n `169`; fx avg `0.0101` n `6`; index avg `-0.1895` n `27`; metal avg `0.9362` n `21`; unknown avg `190.6252` n `1059`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
