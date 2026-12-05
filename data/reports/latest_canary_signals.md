# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T02:07:28.217077+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-7.9535` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-7.9449` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `7.8927` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-6.6528` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.02` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0329` n `13`; crypto_alt avg `0.3471` n `240`; crypto_major avg `0.4078` n `8`; equity avg `0.1469` n `169`; fx avg `-0.0018` n `6`; index avg `0.021` n `27`; metal avg `0.0388` n `21`; unknown avg `0.8031` n `1250`
- 1h: commodity avg `-0.0285` n `13`; crypto_alt avg `-0.4485` n `240`; crypto_major avg `-0.7077` n `8`; equity avg `0.2592` n `169`; fx avg `-0.0016` n `6`; index avg `0.0325` n `27`; metal avg `0.0447` n `21`; unknown avg `0.5696` n `1254`
- 4h: commodity avg `-0.1117` n `13`; crypto_alt avg `-9.1068` n `240`; crypto_major avg `-8.0652` n `8`; equity avg `-1.4124` n `169`; fx avg `-0.0196` n `6`; index avg `-0.1725` n `27`; metal avg `-0.1203` n `21`; unknown avg `134.8894` n `1224`
- 24h: commodity avg `-1.0056` n `13`; crypto_alt avg `-14.1771` n `240`; crypto_major avg `-14.3063` n `8`; equity avg `-5.9398` n `169`; fx avg `0.0145` n `6`; index avg `-0.6609` n `27`; metal avg `0.2659` n `21`; unknown avg `1.8304` n `1015`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1364`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
