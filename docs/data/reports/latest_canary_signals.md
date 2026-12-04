# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T23:37:28.620996+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-7.8617` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-7.7918` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `7.7749` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_commodity_crypto_divergence: score `-5.8153` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `5.7212` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-5.6237` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `-5.6215` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `-4.8589` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0453` n `13`; crypto_alt avg `-0.0973` n `240`; crypto_major avg `0.1873` n `8`; equity avg `-0.1338` n `169`; fx avg `-0.0041` n `6`; index avg `-0.0072` n `27`; metal avg `0.0392` n `21`; unknown avg `-0.0096` n `1270`
- 1h: commodity avg `-0.0302` n `13`; crypto_alt avg `-7.4791` n `240`; crypto_major avg `-5.8455` n `8`; equity avg `-0.9866` n `169`; fx avg `-0.0492` n `6`; index avg `-0.1243` n `27`; metal avg `-0.224` n `21`; unknown avg `8.2049` n `1248`
- 4h: commodity avg `-0.1294` n `13`; crypto_alt avg `-9.4768` n `240`; crypto_major avg `-7.9911` n `8`; equity avg `-2.3674` n `169`; fx avg `-0.0581` n `6`; index avg `-0.2162` n `27`; metal avg `-0.1993` n `21`; unknown avg `1.0111` n `1137`
- 24h: commodity avg `-0.9115` n `13`; crypto_alt avg `-13.4704` n `240`; crypto_major avg `-12.9561` n `8`; equity avg `-5.44` n `169`; fx avg `-0.0408` n `6`; index avg `-0.6158` n `27`; metal avg `0.2096` n `21`; unknown avg `9.9034` n `1009`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1306`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
