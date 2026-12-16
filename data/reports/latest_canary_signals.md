# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T02:22:30.551028+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0818` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0554` n `13`; crypto_alt avg `-0.0036` n `240`; crypto_major avg `-0.0567` n `8`; equity avg `0.1979` n `169`; fx avg `-0.0073` n `6`; index avg `0.0316` n `27`; metal avg `-0.0342` n `21`; unknown avg `3912.5374` n `1278`
- 1h: commodity avg `0.05` n `13`; crypto_alt avg `0.4824` n `240`; crypto_major avg `-0.0365` n `8`; equity avg `0.3119` n `169`; fx avg `0.013` n `6`; index avg `0.0943` n `27`; metal avg `-0.1185` n `21`; unknown avg `1.0506` n `1260`
- 4h: commodity avg `0.1444` n `13`; crypto_alt avg `0.0966` n `240`; crypto_major avg `-1.0964` n `8`; equity avg `-0.5801` n `169`; fx avg `0.1453` n `6`; index avg `-0.0146` n `27`; metal avg `-0.3019` n `21`; unknown avg `4.4566` n `1238`
- 24h: commodity avg `-0.0451` n `13`; crypto_alt avg `1.0966` n `240`; crypto_major avg `-0.4107` n `8`; equity avg `-0.9486` n `169`; fx avg `0.2976` n `6`; index avg `-0.1613` n `27`; metal avg `0.0692` n `21`; unknown avg `45.3104` n `1125`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1666`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1639`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1577`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1547`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1456`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1277`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1277`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1206`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
