# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T14:22:32.418514+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0737` n `13`; crypto_alt avg `-0.1506` n `240`; crypto_major avg `0.1427` n `8`; equity avg `-0.2238` n `169`; fx avg `0.0048` n `6`; index avg `-0.0316` n `27`; metal avg `-0.013` n `21`; unknown avg `0.5969` n `1270`
- 1h: commodity avg `0.1524` n `13`; crypto_alt avg `-0.1751` n `240`; crypto_major avg `-0.0194` n `8`; equity avg `-0.6909` n `169`; fx avg `-0.0415` n `6`; index avg `-0.0905` n `27`; metal avg `-0.2304` n `21`; unknown avg `495.6563` n `1262`
- 4h: commodity avg `0.4668` n `13`; crypto_alt avg `0.3902` n `240`; crypto_major avg `1.0217` n `8`; equity avg `-0.1212` n `169`; fx avg `-0.0719` n `6`; index avg `-0.0309` n `27`; metal avg `0.015` n `21`; unknown avg `0.3549` n `1246`
- 24h: commodity avg `0.1081` n `13`; crypto_alt avg `0.2372` n `240`; crypto_major avg `-0.9521` n `8`; equity avg `0.7998` n `169`; fx avg `-0.114` n `6`; index avg `-0.0305` n `27`; metal avg `-0.174` n `21`; unknown avg `79.6193` n `1072`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1474`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1167`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0562`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0556`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0448`, n `668`, weak_sample_signal
