# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T18:37:25.910992+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.4623` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.2493` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.1881` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.1373` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.1092` n `13`; crypto_alt avg `0.0852` n `240`; crypto_major avg `0.1246` n `8`; equity avg `0.1353` n `169`; fx avg `-0.0037` n `6`; index avg `0.0132` n `27`; metal avg `0.0351` n `21`; unknown avg `-0.161` n `1267`
- 1h: commodity avg `0.0616` n `13`; crypto_alt avg `-0.0235` n `240`; crypto_major avg `-0.4412` n `8`; equity avg `-0.0261` n `169`; fx avg `-0.0171` n `6`; index avg `-0.0119` n `27`; metal avg `-0.0214` n `21`; unknown avg `43.4887` n `1249`
- 4h: commodity avg `-0.0017` n `13`; crypto_alt avg `-1.9943` n `240`; crypto_major avg `-2.251` n `8`; equity avg `-0.1137` n `169`; fx avg `-0.0073` n `6`; index avg `-0.0629` n `27`; metal avg `0.2113` n `21`; unknown avg `257.0975` n `1233`
- 24h: commodity avg `-0.8736` n `13`; crypto_alt avg `-3.3522` n `240`; crypto_major avg `-3.7963` n `8`; equity avg `-2.9343` n `169`; fx avg `0.0098` n `6`; index avg `-0.3938` n `27`; metal avg `0.0277` n `21`; unknown avg `11.3449` n `1091`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
