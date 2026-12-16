# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T00:37:43.518697+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2987` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0226` n `13`; crypto_alt avg `0.4953` n `240`; crypto_major avg `0.3038` n `8`; equity avg `0.0451` n `169`; fx avg `0.0434` n `6`; index avg `0.0292` n `27`; metal avg `0.0365` n `21`; unknown avg `-0.1106` n `1278`
- 1h: commodity avg `-0.0166` n `13`; crypto_alt avg `0.3363` n `240`; crypto_major avg `0.4131` n `8`; equity avg `-0.3267` n `169`; fx avg `0.1564` n `6`; index avg `-0.0486` n `27`; metal avg `-0.0047` n `21`; unknown avg `0.6055` n `1250`
- 4h: commodity avg `0.0059` n `13`; crypto_alt avg `-0.4637` n `240`; crypto_major avg `-1.474` n `8`; equity avg `-1.1715` n `169`; fx avg `0.1143` n `6`; index avg `-0.1753` n `27`; metal avg `-0.1446` n `21`; unknown avg `2.5281` n `1212`
- 24h: commodity avg `-0.2697` n `13`; crypto_alt avg `0.14` n `240`; crypto_major avg `-0.5238` n `8`; equity avg `-1.7924` n `169`; fx avg `0.3517` n `6`; index avg `-0.3637` n `27`; metal avg `0.2346` n `21`; unknown avg `44.424` n `1133`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1636`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1559`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1388`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1304`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1276`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0984`, n `668`, weak_sample_signal
