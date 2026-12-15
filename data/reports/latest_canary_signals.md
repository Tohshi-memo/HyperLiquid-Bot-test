# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T07:07:38.903323+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.9666` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-1.8867` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.8383` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0765` n `13`; crypto_alt avg `-0.002` n `240`; crypto_major avg `0.1472` n `8`; equity avg `0.0154` n `169`; fx avg `-0.0277` n `6`; index avg `0.0098` n `27`; metal avg `0.0536` n `21`; unknown avg `1.0534` n `1262`
- 1h: commodity avg `-0.0503` n `13`; crypto_alt avg `-0.3328` n `240`; crypto_major avg `-0.5525` n `8`; equity avg `-0.0476` n `169`; fx avg `-0.029` n `6`; index avg `0.0087` n `27`; metal avg `0.0595` n `21`; unknown avg `0.5312` n `1254`
- 4h: commodity avg `0.1514` n `13`; crypto_alt avg `-0.9134` n `240`; crypto_major avg `-1.8159` n `8`; equity avg `0.0708` n `169`; fx avg `0.049` n `6`; index avg `0.0224` n `27`; metal avg `0.1507` n `21`; unknown avg `0.6542` n `1207`
- 24h: commodity avg `-0.327` n `13`; crypto_alt avg `-5.2481` n `240`; crypto_major avg `-5.513` n `8`; equity avg `-1.6693` n `169`; fx avg `0.0691` n `6`; index avg `-0.1983` n `27`; metal avg `-0.2536` n `21`; unknown avg `261.1722` n `965`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1567`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1258`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1237`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
