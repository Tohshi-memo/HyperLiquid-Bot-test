# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T08:22:27.489815+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.7118` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.2043` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0126` n `13`; crypto_alt avg `-0.0018` n `240`; crypto_major avg `-0.013` n `8`; equity avg `-0.2248` n `169`; fx avg `0.0166` n `6`; index avg `-0.0184` n `27`; metal avg `-0.0096` n `21`; unknown avg `1.4149` n `1208`
- 1h: commodity avg `-0.1327` n `13`; crypto_alt avg `-0.477` n `240`; crypto_major avg `-0.7448` n `8`; equity avg `-0.4959` n `169`; fx avg `0.0403` n `6`; index avg `-0.0493` n `27`; metal avg `0.1809` n `21`; unknown avg `555.0177` n `1106`
- 4h: commodity avg `-0.4452` n `13`; crypto_alt avg `-1.2182` n `240`; crypto_major avg `-1.3154` n `8`; equity avg `-0.602` n `169`; fx avg `0.017` n `6`; index avg `-0.1111` n `27`; metal avg `0.3964` n `21`; unknown avg `583.0606` n `1052`
- 24h: commodity avg `-0.3916` n `13`; crypto_alt avg `-3.6057` n `240`; crypto_major avg `-3.6211` n `8`; equity avg `-4.3588` n `169`; fx avg `-0.0645` n `6`; index avg `-0.6122` n `27`; metal avg `-0.7535` n `21`; unknown avg `7.8967` n `1004`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1678`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1648`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1384`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1261`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1257`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
