# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T07:37:31.523342+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.2261` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.8105` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7305` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0268` n `13`; crypto_alt avg `0.0889` n `240`; crypto_major avg `0.0998` n `8`; equity avg `-0.0712` n `188`; fx avg `-0.0156` n `6`; index avg `-0.0076` n `27`; metal avg `-0.0196` n `21`; unknown avg `16.4816` n `1290`
- 1h: commodity avg `0.187` n `13`; crypto_alt avg `0.3029` n `240`; crypto_major avg `0.0789` n `8`; equity avg `-0.5862` n `188`; fx avg `-0.0157` n `6`; index avg `-0.054` n `27`; metal avg `-0.0599` n `21`; unknown avg `11.994` n `1274`
- 4h: commodity avg `0.2591` n `13`; crypto_alt avg `-1.4994` n `240`; crypto_major avg `-1.967` n `8`; equity avg `-1.6811` n `188`; fx avg `-0.0028` n `6`; index avg `-0.1565` n `27`; metal avg `-0.2365` n `21`; unknown avg `6.0831` n `1226`
- 24h: commodity avg `0.6621` n `13`; crypto_alt avg `-3.034` n `240`; crypto_major avg `-3.0342` n `8`; equity avg `-3.027` n `187`; fx avg `0.0512` n `6`; index avg `-0.2564` n `27`; metal avg `-0.5364` n `21`; unknown avg `0.1068` n `796`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1255`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
