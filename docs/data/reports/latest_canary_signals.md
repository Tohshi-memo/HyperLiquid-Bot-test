# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T23:52:30.933415+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-7.351` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-7.2455` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `7.2364` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-5.2775` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0155` n `13`; crypto_alt avg `0.3136` n `240`; crypto_major avg `0.5273` n `8`; equity avg `0.1432` n `169`; fx avg `0.0056` n `6`; index avg `0.0014` n `27`; metal avg `0.0022` n `21`; unknown avg `18.8362` n `1270`
- 1h: commodity avg `0.0423` n `13`; crypto_alt avg `-0.9866` n `240`; crypto_major avg `0.2274` n `8`; equity avg `-0.3145` n `169`; fx avg `-0.0288` n `6`; index avg `-0.077` n `27`; metal avg `-0.0928` n `21`; unknown avg `0.3102` n `1246`
- 4h: commodity avg `-0.0942` n `13`; crypto_alt avg `-9.1041` n `240`; crypto_major avg `-7.4452` n `8`; equity avg `-2.1677` n `169`; fx avg `-0.047` n `6`; index avg `-0.2088` n `27`; metal avg `-0.1997` n `21`; unknown avg `1.2886` n `1139`
- 24h: commodity avg `-0.8797` n `13`; crypto_alt avg `-13.3626` n `240`; crypto_major avg `-12.5694` n `8`; equity avg `-5.4093` n `169`; fx avg `-0.0039` n `6`; index avg `-0.6142` n `27`; metal avg `0.1442` n `21`; unknown avg `33.0871` n `1011`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1328`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
