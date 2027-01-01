# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T23:22:29.119225+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.4` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-3.5789` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.8223` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.7587` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.9847` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0333` n `13`; crypto_alt avg `0.2291` n `240`; crypto_major avg `0.2232` n `8`; equity avg `-0.0669` n `212`; fx avg `0.003` n `6`; index avg `-0.0193` n `27`; metal avg `0.0307` n `21`; unknown avg `0.3667` n `1499`
- 1h: commodity avg `0.2945` n `13`; crypto_alt avg `-0.883` n `240`; crypto_major avg `-0.7678` n `8`; equity avg `-0.5508` n `212`; fx avg `-0.0014` n `6`; index avg `-0.09` n `27`; metal avg `0.0023` n `21`; unknown avg `1.0712` n `1477`
- 4h: commodity avg `0.6841` n `13`; crypto_alt avg `-2.7151` n `240`; crypto_major avg `-2.8948` n `8`; equity avg `-0.9101` n `212`; fx avg `-0.0235` n `6`; index avg `-0.1361` n `27`; metal avg `-0.0725` n `21`; unknown avg `1.1821` n `1237`
- 24h: commodity avg `0.787` n `13`; crypto_alt avg `-1.2626` n `240`; crypto_major avg `-1.8942` n `8`; equity avg `-0.7775` n `212`; fx avg `0.0049` n `6`; index avg `-0.118` n `27`; metal avg `-0.082` n `21`; unknown avg `0.4199` n `1085`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1294`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1229`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1224`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1203`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1062`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
