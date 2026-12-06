# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T15:52:28.979921+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.3356` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.3085` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0083` n `13`; crypto_alt avg `-0.0958` n `240`; crypto_major avg `-0.3226` n `8`; equity avg `-0.0453` n `169`; fx avg `0.001` n `6`; index avg `0.0018` n `27`; metal avg `0.0012` n `21`; unknown avg `2.2383` n `1271`
- 1h: commodity avg `0.0171` n `13`; crypto_alt avg `0.765` n `240`; crypto_major avg `0.7561` n `8`; equity avg `-0.0762` n `169`; fx avg `0.004` n `6`; index avg `0.0081` n `27`; metal avg `0.0186` n `21`; unknown avg `130.2946` n `1257`
- 4h: commodity avg `0.0422` n `13`; crypto_alt avg `2.042` n `240`; crypto_major avg `2.3778` n `8`; equity avg `0.9823` n `169`; fx avg `0.018` n `6`; index avg `0.1413` n `27`; metal avg `0.0693` n `21`; unknown avg `20.1011` n `1247`
- 24h: commodity avg `0.1515` n `13`; crypto_alt avg `9.2222` n `240`; crypto_major avg `10.1235` n `8`; equity avg `2.3432` n `169`; fx avg `0.0463` n `6`; index avg `0.1616` n `27`; metal avg `0.1534` n `21`; unknown avg `74.2556` n `1083`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1515`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1289`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
