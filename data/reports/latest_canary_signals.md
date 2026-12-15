# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T08:22:32.911179+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.0266` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.6351` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.6274` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0278` n `13`; crypto_alt avg `-0.2378` n `240`; crypto_major avg `-0.4301` n `8`; equity avg `-0.0921` n `169`; fx avg `0.0023` n `6`; index avg `-0.0181` n `27`; metal avg `-0.0285` n `21`; unknown avg `0.2433` n `1278`
- 1h: commodity avg `-0.0382` n `13`; crypto_alt avg `-0.5877` n `240`; crypto_major avg `-0.4689` n `8`; equity avg `-0.1763` n `169`; fx avg `0.0194` n `6`; index avg `-0.0261` n `27`; metal avg `-0.0689` n `21`; unknown avg `0.2806` n `1224`
- 4h: commodity avg `0.1093` n `13`; crypto_alt avg `-1.1964` n `240`; crypto_major avg `-1.5365` n `8`; equity avg `0.4901` n `169`; fx avg `0.0214` n `6`; index avg `0.0909` n `27`; metal avg `0.0986` n `21`; unknown avg `0.5313` n `1191`
- 24h: commodity avg `-0.3721` n `13`; crypto_alt avg `-5.1216` n `240`; crypto_major avg `-5.5716` n `8`; equity avg `-1.6613` n `169`; fx avg `0.1016` n `6`; index avg `-0.213` n `27`; metal avg `0.0179` n `21`; unknown avg `251.9419` n `997`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1551`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1376`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1271`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.11`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1085`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1004`, n `668`, weak_sample_signal
