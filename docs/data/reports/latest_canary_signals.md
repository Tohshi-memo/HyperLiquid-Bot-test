# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T23:37:43.039420+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.1571` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.1174` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.0435` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.07` n `13`; crypto_alt avg `-0.099` n `240`; crypto_major avg `-0.015` n `8`; equity avg `-0.0836` n `169`; fx avg `-0.0041` n `6`; index avg `0.0104` n `27`; metal avg `-0.0149` n `21`; unknown avg `-0.3835` n `1281`
- 1h: commodity avg `0.0209` n `13`; crypto_alt avg `-0.1864` n `240`; crypto_major avg `-0.1989` n `8`; equity avg `0.0787` n `169`; fx avg `-0.0013` n `6`; index avg `0.0515` n `27`; metal avg `-0.0287` n `21`; unknown avg `2.9878` n `1259`
- 4h: commodity avg `-0.1342` n `13`; crypto_alt avg `-1.9198` n `240`; crypto_major avg `-2.1777` n `8`; equity avg `-0.8039` n `169`; fx avg `-0.0078` n `6`; index avg `-0.0206` n `27`; metal avg `-0.0603` n `21`; unknown avg `0.353` n `1201`
- 24h: commodity avg `-0.2243` n `13`; crypto_alt avg `-3.1163` n `240`; crypto_major avg `-3.4116` n `8`; equity avg `-2.0609` n `169`; fx avg `-0.1442` n `6`; index avg `-0.1585` n `27`; metal avg `-0.9908` n `21`; unknown avg `0.3181` n `983`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.144`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1254`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1032`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
