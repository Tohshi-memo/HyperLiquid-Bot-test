# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T11:07:23.972961+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.8001` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.6804` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.022` n `13`; crypto_alt avg `0.1951` n `240`; crypto_major avg `0.3569` n `8`; equity avg `0.2272` n `169`; fx avg `-0.0141` n `6`; index avg `0.0378` n `27`; metal avg `0.0152` n `21`; unknown avg `0.2057` n `1264`
- 1h: commodity avg `-0.0354` n `13`; crypto_alt avg `0.0047` n `240`; crypto_major avg `0.6453` n `8`; equity avg `-0.0291` n `169`; fx avg `-0.0005` n `6`; index avg `0.0065` n `27`; metal avg `-0.0415` n `21`; unknown avg `0.1747` n `1264`
- 4h: commodity avg `-0.2895` n `13`; crypto_alt avg `1.0506` n `240`; crypto_major avg `1.6731` n `8`; equity avg `-0.127` n `169`; fx avg `0.029` n `6`; index avg `-0.025` n `27`; metal avg `-0.0073` n `21`; unknown avg `0.3521` n `1188`
- 24h: commodity avg `-0.6502` n `13`; crypto_alt avg `-3.7446` n `240`; crypto_major avg `-3.1153` n `8`; equity avg `-1.5691` n `169`; fx avg `0.0534` n `6`; index avg `-0.1827` n `27`; metal avg `0.0848` n `21`; unknown avg `0.203` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1561`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1395`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1051`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
