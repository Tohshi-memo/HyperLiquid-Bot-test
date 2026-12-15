# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T23:37:38.826825+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.2939` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.0273` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.994` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.0637` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0185` n `13`; crypto_alt avg `-0.0427` n `240`; crypto_major avg `-0.2802` n `8`; equity avg `-0.2368` n `169`; fx avg `-0.0131` n `6`; index avg `-0.0213` n `27`; metal avg `-0.0146` n `21`; unknown avg `1.4762` n `1272`
- 1h: commodity avg `-0.0087` n `13`; crypto_alt avg `-0.4964` n `240`; crypto_major avg `-1.1144` n `8`; equity avg `-0.352` n `169`; fx avg `-0.0172` n `6`; index avg `-0.0507` n `27`; metal avg `-0.0876` n `21`; unknown avg `2.4916` n `1258`
- 4h: commodity avg `0.0749` n `13`; crypto_alt avg `-1.0928` n `240`; crypto_major avg `-2.219` n `8`; equity avg `-1.1871` n `169`; fx avg `-0.0385` n `6`; index avg `-0.1917` n `27`; metal avg `-0.225` n `21`; unknown avg `2.8085` n `1208`
- 24h: commodity avg `-0.2369` n `13`; crypto_alt avg `-0.4964` n `240`; crypto_major avg `-1.0734` n `8`; equity avg `-1.2552` n `169`; fx avg `0.2204` n `6`; index avg `-0.3442` n `27`; metal avg `0.3337` n `21`; unknown avg `0.6262` n `1129`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1543`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1361`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1352`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1264`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1252`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1226`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
