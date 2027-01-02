# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T01:37:30.550932+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.95` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-2.3574` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.6344` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.6212` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0799` n `13`; crypto_alt avg `0.5588` n `240`; crypto_major avg `0.552` n `8`; equity avg `0.1233` n `212`; fx avg `0.0` n `6`; index avg `0.0098` n `27`; metal avg `0.0031` n `21`; unknown avg `0.9159` n `1503`
- 1h: commodity avg `0.1775` n `13`; crypto_alt avg `0.3141` n `240`; crypto_major avg `0.7656` n `8`; equity avg `0.1753` n `212`; fx avg `-0.0096` n `6`; index avg `0.0225` n `27`; metal avg `-0.038` n `21`; unknown avg `2.0595` n `1479`
- 4h: commodity avg `0.5977` n `13`; crypto_alt avg `-2.3598` n `240`; crypto_major avg `-1.7597` n `8`; equity avg `-0.6713` n `212`; fx avg `-0.0387` n `6`; index avg `-0.1253` n `27`; metal avg `-0.1385` n `21`; unknown avg `1.4961` n `1423`
- 24h: commodity avg `1.0333` n `13`; crypto_alt avg `-2.5021` n `240`; crypto_major avg `-2.4158` n `8`; equity avg `-0.9153` n `212`; fx avg `-0.0255` n `6`; index avg `-0.1545` n `27`; metal avg `-0.1344` n `21`; unknown avg `1.2226` n `1127`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1505`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1319`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1294`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1255`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.122`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1202`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1144`, n `668`, weak_sample_signal
