# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T08:07:27.804458+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0445` n `13`; crypto_alt avg `0.2259` n `240`; crypto_major avg `0.295` n `8`; equity avg `-0.0827` n `196`; fx avg `0.0079` n `6`; index avg `-0.0106` n `27`; metal avg `-0.005` n `21`; unknown avg `12.8488` n `1314`
- 1h: commodity avg `-0.0288` n `13`; crypto_alt avg `0.5335` n `240`; crypto_major avg `0.4629` n `8`; equity avg `0.0561` n `196`; fx avg `0.0135` n `6`; index avg `-0.0004` n `27`; metal avg `0.0173` n `21`; unknown avg `19.5673` n `1312`
- 4h: commodity avg `-0.119` n `13`; crypto_alt avg `1.1698` n `240`; crypto_major avg `1.3536` n `8`; equity avg `0.2503` n `196`; fx avg `0.0241` n `6`; index avg `0.0056` n `27`; metal avg `0.2275` n `21`; unknown avg `19.4923` n `1262`
- 24h: commodity avg `-0.5244` n `13`; crypto_alt avg `1.7136` n `240`; crypto_major avg `1.787` n `8`; equity avg `1.5745` n `196`; fx avg `0.0099` n `6`; index avg `0.1098` n `27`; metal avg `0.7819` n `21`; unknown avg `32.0712` n `1074`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1339`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
