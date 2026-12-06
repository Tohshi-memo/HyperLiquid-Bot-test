# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T13:52:26.192352+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.214` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.1622` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `1.7789` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.485` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0078` n `13`; crypto_alt avg `0.2439` n `240`; crypto_major avg `0.1031` n `8`; equity avg `-0.0168` n `169`; fx avg `-0.0018` n `6`; index avg `-0.0004` n `27`; metal avg `0.0032` n `21`; unknown avg `18.8005` n `1271`
- 1h: commodity avg `-0.0022` n `13`; crypto_alt avg `-0.839` n `240`; crypto_major avg `-1.4871` n `8`; equity avg `-0.1631` n `169`; fx avg `0.004` n `6`; index avg `-0.0021` n `27`; metal avg `0.0073` n `21`; unknown avg `0.259` n `1255`
- 4h: commodity avg `0.0685` n `13`; crypto_alt avg `2.3493` n `240`; crypto_major avg `2.2307` n `8`; equity avg `0.4518` n `169`; fx avg `-0.0109` n `6`; index avg `0.0805` n `27`; metal avg `0.0167` n `21`; unknown avg `52.2959` n `1207`
- 24h: commodity avg `0.17` n `13`; crypto_alt avg `7.3296` n `240`; crypto_major avg `8.0923` n `8`; equity avg `1.4728` n `169`; fx avg `0.0696` n `6`; index avg `0.0539` n `27`; metal avg `0.1313` n `21`; unknown avg `70.612` n `1077`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1467`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1217`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.105`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
