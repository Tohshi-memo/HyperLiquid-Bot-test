# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T22:37:29.504636+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0538` n `13`; crypto_alt avg `0.325` n `240`; crypto_major avg `0.1611` n `8`; equity avg `-0.0184` n `169`; fx avg `-0.0041` n `6`; index avg `0.0006` n `27`; metal avg `-0.0107` n `21`; unknown avg `-0.054` n `1273`
- 1h: commodity avg `-0.0676` n `13`; crypto_alt avg `0.1471` n `240`; crypto_major avg `0.2272` n `8`; equity avg `-0.0374` n `169`; fx avg `-0.0155` n `6`; index avg `-0.0036` n `27`; metal avg `-0.0246` n `21`; unknown avg `0.7801` n `1253`
- 4h: commodity avg `-0.296` n `13`; crypto_alt avg `-0.1772` n `240`; crypto_major avg `0.2938` n `8`; equity avg `-0.3922` n `169`; fx avg `-0.0074` n `6`; index avg `-0.0555` n `27`; metal avg `0.0194` n `21`; unknown avg `0.8681` n `1173`
- 24h: commodity avg `-1.4142` n `13`; crypto_alt avg `0.3214` n `240`; crypto_major avg `-0.9326` n `8`; equity avg `1.0398` n `169`; fx avg `-0.0677` n `6`; index avg `0.1094` n `27`; metal avg `0.3086` n `21`; unknown avg `212.9215` n `960`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1756`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1109`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
