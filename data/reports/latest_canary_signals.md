# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T03:37:28.133145+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.9` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `2.4203` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.3366` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.274` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.5451` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.064` n `13`; crypto_alt avg `-0.1342` n `240`; crypto_major avg `-0.084` n `8`; equity avg `-0.1254` n `188`; fx avg `0.0004` n `6`; index avg `-0.0082` n `27`; metal avg `-0.0634` n `21`; unknown avg `3.6926` n `1368`
- 1h: commodity avg `-0.0056` n `13`; crypto_alt avg `0.1431` n `240`; crypto_major avg `0.1262` n `8`; equity avg `-0.0927` n `188`; fx avg `-0.0053` n `6`; index avg `-0.0078` n `27`; metal avg `-0.185` n `21`; unknown avg `4.4881` n `1356`
- 4h: commodity avg `-0.1858` n `13`; crypto_alt avg `-1.845` n `240`; crypto_major avg `-2.4598` n `8`; equity avg `-0.9147` n `188`; fx avg `-0.0222` n `6`; index avg `-0.0395` n `27`; metal avg `-0.1232` n `21`; unknown avg `4.05` n `1340`
- 24h: commodity avg `0.574` n `13`; crypto_alt avg `0.1521` n `240`; crypto_major avg `1.236` n `8`; equity avg `-2.5722` n `188`; fx avg `0.0146` n `6`; index avg `-0.1936` n `27`; metal avg `-0.2466` n `21`; unknown avg `2.8821` n `1020`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0724`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0565`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0537`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.053`, n `668`, weak_sample_signal
