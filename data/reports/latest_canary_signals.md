# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T17:07:37.550563+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.2002` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.2036` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.0916` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.0519` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.1122` n `13`; crypto_alt avg `-0.2418` n `240`; crypto_major avg `-0.3988` n `8`; equity avg `0.001` n `169`; fx avg `-0.0035` n `6`; index avg `0.0017` n `27`; metal avg `-0.0227` n `21`; unknown avg `0.0572` n `1247`
- 1h: commodity avg `0.0957` n `13`; crypto_alt avg `-0.2373` n `240`; crypto_major avg `-0.7459` n `8`; equity avg `0.6921` n `169`; fx avg `0.0005` n `6`; index avg `0.0465` n `27`; metal avg `0.0938` n `21`; unknown avg `-0.0254` n `1245`
- 4h: commodity avg `-0.1173` n `13`; crypto_alt avg `-2.0203` n `240`; crypto_major avg `-2.2089` n `8`; equity avg `-0.157` n `169`; fx avg `0.0662` n `6`; index avg `-0.0053` n `27`; metal avg `0.9913` n `21`; unknown avg `11.4998` n `1237`
- 24h: commodity avg `-1.0732` n `13`; crypto_alt avg `-3.818` n `240`; crypto_major avg `-4.6404` n `8`; equity avg `-3.368` n `169`; fx avg `0.0258` n `6`; index avg `-0.3987` n `27`; metal avg `0.1418` n `21`; unknown avg `156.761` n `1097`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.112`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
