# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T07:52:24.665350+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.802` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.5765` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.4239` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0311` n `13`; crypto_alt avg `-0.0051` n `240`; crypto_major avg `-0.0813` n `8`; equity avg `-0.023` n `169`; fx avg `0.0043` n `6`; index avg `0.0086` n `27`; metal avg `0.0347` n `21`; unknown avg `0.8591` n `1282`
- 1h: commodity avg `-0.0756` n `13`; crypto_alt avg `0.027` n `240`; crypto_major avg `0.2851` n `8`; equity avg `0.2092` n `169`; fx avg `-0.0191` n `6`; index avg `0.0446` n `27`; metal avg `0.1274` n `21`; unknown avg `7.0968` n `1264`
- 4h: commodity avg `0.1435` n `13`; crypto_alt avg `-0.8869` n `240`; crypto_major avg `-1.3325` n `8`; equity avg `0.4695` n `169`; fx avg `0.0179` n `6`; index avg `0.0914` n `27`; metal avg `0.244` n `21`; unknown avg `1.4728` n `1213`
- 24h: commodity avg `-0.3128` n `13`; crypto_alt avg `-4.8992` n `240`; crypto_major avg `-5.1256` n `8`; equity avg `-1.3824` n `169`; fx avg `0.1097` n `6`; index avg `-0.1633` n `27`; metal avg `-0.0736` n `21`; unknown avg `260.5971` n `965`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1548`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1261`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
