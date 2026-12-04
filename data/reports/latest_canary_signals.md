# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T16:52:33.291621+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.8828` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.9179` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.6806` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0101` n `13`; crypto_alt avg `0.4535` n `240`; crypto_major avg `0.1592` n `8`; equity avg `0.0913` n `169`; fx avg `0.0044` n `6`; index avg `-0.0061` n `27`; metal avg `0.1467` n `21`; unknown avg `3.9207` n `1267`
- 1h: commodity avg `0.2039` n `13`; crypto_alt avg `-0.0801` n `240`; crypto_major avg `-0.2852` n `8`; equity avg `0.8632` n `169`; fx avg `0.0266` n `6`; index avg `0.0468` n `27`; metal avg `0.211` n `21`; unknown avg `0.2927` n `1239`
- 4h: commodity avg `-0.0162` n `13`; crypto_alt avg `-2.1448` n `240`; crypto_major avg `-1.9493` n `8`; equity avg `-0.2687` n `169`; fx avg `0.0502` n `6`; index avg `-0.0314` n `27`; metal avg `0.9335` n `21`; unknown avg `7.6302` n `1239`
- 24h: commodity avg `-0.9771` n `13`; crypto_alt avg `-4.0059` n `240`; crypto_major avg `-4.7865` n `8`; equity avg `-3.377` n `169`; fx avg `0.0159` n `6`; index avg `-0.3976` n `27`; metal avg `0.1508` n `21`; unknown avg `337.6762` n `1101`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
