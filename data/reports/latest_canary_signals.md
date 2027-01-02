# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T01:52:25.628800+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.94` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-2.2611` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.246` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.2056` n `13`; crypto_alt avg `-0.0687` n `240`; crypto_major avg `-0.1153` n `8`; equity avg `0.0564` n `212`; fx avg `0.001` n `6`; index avg `-0.0001` n `27`; metal avg `-0.002` n `21`; unknown avg `0.5179` n `1503`
- 1h: commodity avg `0.4319` n `13`; crypto_alt avg `0.2524` n `240`; crypto_major avg `0.7016` n `8`; equity avg `0.1752` n `212`; fx avg `-0.0073` n `6`; index avg `0.0126` n `27`; metal avg `-0.0405` n `21`; unknown avg `0.7149` n `1479`
- 4h: commodity avg `0.896` n `13`; crypto_alt avg `-2.0632` n `240`; crypto_major avg `-1.3651` n `8`; equity avg `-0.5676` n `212`; fx avg `-0.0275` n `6`; index avg `-0.1191` n `27`; metal avg `-0.1281` n `21`; unknown avg `0.9022` n `1427`
- 24h: commodity avg `1.2577` n `13`; crypto_alt avg `-2.448` n `240`; crypto_major avg `-2.5624` n `8`; equity avg `-0.9378` n `212`; fx avg `-0.0259` n `6`; index avg `-0.1584` n `27`; metal avg `-0.1292` n `21`; unknown avg `1.2478` n `1127`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1748`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1342`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1297`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1254`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.121`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1202`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
