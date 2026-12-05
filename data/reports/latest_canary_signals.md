# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T00:22:25.415122+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-5.9607` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-5.8689` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `5.8156` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-4.5422` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0128` n `13`; crypto_alt avg `0.762` n `240`; crypto_major avg `0.8409` n `8`; equity avg `0.0179` n `169`; fx avg `0.0239` n `6`; index avg `-0.0136` n `27`; metal avg `0.0237` n `21`; unknown avg `0.2087` n `1260`
- 1h: commodity avg `0.0678` n `13`; crypto_alt avg `0.6005` n `240`; crypto_major avg `0.8379` n `8`; equity avg `-0.0658` n `169`; fx avg `0.0286` n `6`; index avg `-0.0307` n `27`; metal avg `0.0604` n `21`; unknown avg `-0.2013` n `1244`
- 4h: commodity avg `-0.0229` n `13`; crypto_alt avg `-7.6768` n `240`; crypto_major avg `-5.9836` n `8`; equity avg `-1.4414` n `169`; fx avg `-0.022` n `6`; index avg `-0.168` n `27`; metal avg `-0.1147` n `21`; unknown avg `5.5881` n `1140`
- 24h: commodity avg `-0.8786` n `13`; crypto_alt avg `-12.798` n `240`; crypto_major avg `-12.468` n `8`; equity avg `-5.3714` n `169`; fx avg `0.0451` n `6`; index avg `-0.6211` n `27`; metal avg `0.1516` n `21`; unknown avg `14.6505` n `1009`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
