# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T01:52:35.060551+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.6206` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.5686` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `2.0114` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0106` n `13`; crypto_alt avg `0.0978` n `240`; crypto_major avg `0.257` n `8`; equity avg `0.1341` n `170`; fx avg `0.0008` n `6`; index avg `0.0094` n `27`; metal avg `-0.0003` n `21`; unknown avg `0.0118` n `1277`
- 1h: commodity avg `0.0093` n `13`; crypto_alt avg `0.8071` n `240`; crypto_major avg `1.1152` n `8`; equity avg `0.1157` n `170`; fx avg `0.0034` n `6`; index avg `-0.0009` n `27`; metal avg `0.0241` n `21`; unknown avg `10.689` n `1263`
- 4h: commodity avg `-0.0304` n `13`; crypto_alt avg `1.7019` n `240`; crypto_major avg `2.5902` n `8`; equity avg `0.5788` n `170`; fx avg `0.0536` n `6`; index avg `0.0103` n `27`; metal avg `0.0216` n `21`; unknown avg `14.4537` n `1229`
- 24h: commodity avg `-0.0631` n `13`; crypto_alt avg `2.5659` n `240`; crypto_major avg `4.5151` n `8`; equity avg `3.2978` n `170`; fx avg `0.0181` n `6`; index avg `0.2625` n `27`; metal avg `-0.1979` n `21`; unknown avg `211.9734` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.07`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
