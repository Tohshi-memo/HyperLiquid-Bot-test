# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T13:22:25.111266+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.9277` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.7643` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.6891` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.2258` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0832` n `13`; crypto_alt avg `-0.1385` n `240`; crypto_major avg `-0.4642` n `8`; equity avg `-0.0728` n `169`; fx avg `0.0153` n `6`; index avg `-0.0032` n `27`; metal avg `0.0525` n `21`; unknown avg `3.9642` n `1270`
- 1h: commodity avg `-0.0767` n `13`; crypto_alt avg `-0.7754` n `240`; crypto_major avg `-1.273` n `8`; equity avg `-0.7326` n `169`; fx avg `-0.0036` n `6`; index avg `-0.0472` n `27`; metal avg `0.0199` n `21`; unknown avg `0.5214` n `1256`
- 4h: commodity avg `-0.3237` n `13`; crypto_alt avg `-1.9963` n `240`; crypto_major avg `-3.088` n `8`; equity avg `-2.0507` n `169`; fx avg `-0.0057` n `6`; index avg `-0.1603` n `27`; metal avg `-0.3989` n `21`; unknown avg `6.2269` n `1242`
- 24h: commodity avg `-0.3392` n `13`; crypto_alt avg `0.0825` n `240`; crypto_major avg `-0.4504` n `8`; equity avg `-2.1436` n `169`; fx avg `-0.0707` n `6`; index avg `-0.1158` n `27`; metal avg `-0.2523` n `21`; unknown avg `156.8157` n `1029`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1326`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1127`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0965`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
