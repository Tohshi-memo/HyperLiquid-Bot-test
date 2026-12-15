# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T04:07:26.946716+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1247` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.006` n `13`; crypto_alt avg `-0.4435` n `240`; crypto_major avg `-0.5668` n `8`; equity avg `-0.138` n `169`; fx avg `-0.0024` n `6`; index avg `-0.0202` n `27`; metal avg `0.0026` n `21`; unknown avg `0.1857` n `1247`
- 1h: commodity avg `0.0027` n `13`; crypto_alt avg `-0.4416` n `240`; crypto_major avg `-0.9198` n `8`; equity avg `-0.3396` n `169`; fx avg `0.0373` n `6`; index avg `-0.0539` n `27`; metal avg `-0.0164` n `21`; unknown avg `0.0068` n `1243`
- 4h: commodity avg `-0.0448` n `13`; crypto_alt avg `-0.8821` n `240`; crypto_major avg `-1.2389` n `8`; equity avg `-0.4194` n `169`; fx avg `0.1559` n `6`; index avg `-0.1142` n `27`; metal avg `0.2604` n `21`; unknown avg `-0.0456` n `1245`
- 24h: commodity avg `-0.4936` n `13`; crypto_alt avg `-4.5893` n `240`; crypto_major avg `-4.3343` n `8`; equity avg `-1.9446` n `169`; fx avg `0.077` n `6`; index avg `-0.2893` n `27`; metal avg `-0.3883` n `21`; unknown avg `257.2297` n `981`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1616`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1425`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1204`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1199`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1179`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1059`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
