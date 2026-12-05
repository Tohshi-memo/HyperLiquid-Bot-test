# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T01:07:38.204651+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-8.2883` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-8.2197` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `8.1559` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-6.7194` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.0672` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0488` n `13`; crypto_alt avg `-0.7167` n `240`; crypto_major avg `-1.0152` n `8`; equity avg `-0.2959` n `169`; fx avg `0.0154` n `6`; index avg `-0.0284` n `27`; metal avg `0.0017` n `21`; unknown avg `18.6289` n `1250`
- 1h: commodity avg `-0.0787` n `13`; crypto_alt avg `-0.8002` n `240`; crypto_major avg `-1.1108` n `8`; equity avg `-0.3535` n `169`; fx avg `0.0287` n `6`; index avg `-0.0436` n `27`; metal avg `0.0715` n `21`; unknown avg `18.5831` n `1252`
- 4h: commodity avg `-0.1339` n `13`; crypto_alt avg `-9.6873` n `240`; crypto_major avg `-8.3536` n `8`; equity avg `-1.6342` n `169`; fx avg `-0.0109` n `6`; index avg `-0.1977` n `27`; metal avg `-0.0653` n `21`; unknown avg `346.6494` n `1174`
- 24h: commodity avg `-1.0099` n `13`; crypto_alt avg `-14.4662` n `240`; crypto_major avg `-14.897` n `8`; equity avg `-6.5996` n `169`; fx avg `0.074` n `6`; index avg `-0.7439` n `27`; metal avg `-0.0007` n `21`; unknown avg `9.528` n `1005`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1373`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
