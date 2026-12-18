# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T23:07:33.668970+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0094` n `13`; crypto_alt avg `-0.2453` n `240`; crypto_major avg `-0.2735` n `8`; equity avg `0.0731` n `170`; fx avg `0.0078` n `6`; index avg `0.0024` n `27`; metal avg `-0.0052` n `21`; unknown avg `-0.0223` n `1245`
- 1h: commodity avg `-0.0376` n `13`; crypto_alt avg `-0.4332` n `240`; crypto_major avg `-0.5308` n `8`; equity avg `0.1066` n `170`; fx avg `0.0169` n `6`; index avg `0.0114` n `27`; metal avg `-0.0225` n `21`; unknown avg `4.2073` n `1239`
- 4h: commodity avg `0.0059` n `13`; crypto_alt avg `0.0195` n `240`; crypto_major avg `0.1298` n `8`; equity avg `0.5692` n `170`; fx avg `0.0444` n `6`; index avg `-0.0157` n `27`; metal avg `0.0071` n `21`; unknown avg `181.7697` n `1061`
- 24h: commodity avg `-0.0806` n `13`; crypto_alt avg `1.0131` n `240`; crypto_major avg `1.5049` n `8`; equity avg `2.7288` n `170`; fx avg `-0.003` n `6`; index avg `0.1725` n `27`; metal avg `-0.1628` n `21`; unknown avg `197.7133` n `961`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
