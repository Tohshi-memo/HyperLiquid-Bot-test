# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T16:52:38.427729+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0096` n `13`; crypto_alt avg `0.5772` n `240`; crypto_major avg `0.5066` n `8`; equity avg `0.2722` n `168`; fx avg `-0.0141` n `6`; index avg `0.0281` n `27`; metal avg `0.0255` n `21`; unknown avg `0.5958` n `1265`
- 1h: commodity avg `-0.1208` n `13`; crypto_alt avg `0.6493` n `240`; crypto_major avg `0.6376` n `8`; equity avg `0.2967` n `168`; fx avg `-0.0378` n `6`; index avg `0.0238` n `27`; metal avg `-0.0061` n `21`; unknown avg `9.6203` n `1243`
- 4h: commodity avg `-0.3041` n `13`; crypto_alt avg `0.1836` n `240`; crypto_major avg `-0.0538` n `8`; equity avg `0.8448` n `168`; fx avg `-0.1107` n `6`; index avg `0.0249` n `27`; metal avg `0.2944` n `21`; unknown avg `5.1001` n `1243`
- 24h: commodity avg `-0.0944` n `13`; crypto_alt avg `-0.3751` n `240`; crypto_major avg `-0.8003` n `8`; equity avg `-0.7291` n `168`; fx avg `-0.02` n `6`; index avg `-0.0396` n `27`; metal avg `0.6717` n `21`; unknown avg `6.1985` n `1104`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0575`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0514`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0504`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.049`, n `668`, weak_sample_signal
