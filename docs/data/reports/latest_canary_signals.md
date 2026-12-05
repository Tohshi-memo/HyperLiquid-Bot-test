# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T15:07:40.574718+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.6248` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.6054` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.6031` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-2.444` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.36` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0109` n `13`; crypto_alt avg `-0.4702` n `240`; crypto_major avg `-0.5356` n `8`; equity avg `-0.1395` n `169`; fx avg `0.0107` n `6`; index avg `-0.0146` n `27`; metal avg `-0.0189` n `21`; unknown avg `5.6608` n `1249`
- 1h: commodity avg `0.0501` n `13`; crypto_alt avg `-0.2953` n `240`; crypto_major avg `-0.5999` n `8`; equity avg `-0.0141` n `169`; fx avg `0.0136` n `6`; index avg `-0.0153` n `27`; metal avg `0.0084` n `21`; unknown avg `165.318` n `1253`
- 4h: commodity avg `-0.0293` n `13`; crypto_alt avg `-2.361` n `240`; crypto_major avg `-2.6347` n `8`; equity avg `-0.1907` n `169`; fx avg `-0.0023` n `6`; index avg `-0.0099` n `27`; metal avg `-0.0316` n `21`; unknown avg `1.5034` n `1235`
- 24h: commodity avg `-0.1769` n `13`; crypto_alt avg `-12.7808` n `240`; crypto_major avg `-13.4234` n `8`; equity avg `-1.0509` n `169`; fx avg `-0.0182` n `6`; index avg `-0.1285` n `27`; metal avg `0.2354` n `21`; unknown avg `189.5161` n `1067`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1071`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1048`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1005`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
