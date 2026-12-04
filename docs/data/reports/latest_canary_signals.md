# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T22:37:36.082079+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.7068` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.5118` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.4382` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0299` n `13`; crypto_alt avg `-0.3105` n `240`; crypto_major avg `-0.1029` n `8`; equity avg `-0.225` n `169`; fx avg `0.0006` n `6`; index avg `-0.0175` n `27`; metal avg `0.0034` n `21`; unknown avg `0.1399` n `1266`
- 1h: commodity avg `-0.0031` n `13`; crypto_alt avg `-1.1709` n `240`; crypto_major avg `-0.8908` n `8`; equity avg `-0.5714` n `169`; fx avg `0.0035` n `6`; index avg `-0.0508` n `27`; metal avg `0.0537` n `21`; unknown avg `160.657` n `1244`
- 4h: commodity avg `-0.1333` n `13`; crypto_alt avg `-2.5237` n `240`; crypto_major avg `-2.5715` n `8`; equity avg `-1.1615` n `169`; fx avg `0.0002` n `6`; index avg `-0.0597` n `27`; metal avg `0.1353` n `21`; unknown avg `-0.302` n `1139`
- 24h: commodity avg `-0.8725` n `13`; crypto_alt avg `-7.9986` n `240`; crypto_major avg `-9.0574` n `8`; equity avg `-4.764` n `169`; fx avg `0.0045` n `6`; index avg `-0.5373` n `27`; metal avg `0.3022` n `21`; unknown avg `31.4644` n `1019`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1228`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
