# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T09:37:30.073054+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0026` n `13`; crypto_alt avg `-0.0507` n `240`; crypto_major avg `-0.0404` n `8`; equity avg `-0.0208` n `169`; fx avg `-0.0005` n `6`; index avg `-0.0038` n `27`; metal avg `0.0009` n `21`; unknown avg `0.0245` n `1276`
- 1h: commodity avg `-0.0061` n `13`; crypto_alt avg `-0.0871` n `240`; crypto_major avg `-0.1768` n `8`; equity avg `-0.0289` n `169`; fx avg `-0.0015` n `6`; index avg `0.0024` n `27`; metal avg `-0.0025` n `21`; unknown avg `0.1437` n `1264`
- 4h: commodity avg `-0.0129` n `13`; crypto_alt avg `-0.4178` n `240`; crypto_major avg `-0.2081` n `8`; equity avg `0.0464` n `169`; fx avg `-0.0094` n `6`; index avg `0.0173` n `27`; metal avg `-0.0072` n `21`; unknown avg `166.7951` n `1198`
- 24h: commodity avg `0.2063` n `13`; crypto_alt avg `0.6523` n `240`; crypto_major avg `1.1673` n `8`; equity avg `0.6071` n `169`; fx avg `0.0053` n `6`; index avg `0.0432` n `27`; metal avg `0.0518` n `21`; unknown avg `111.6515` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1517`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1025`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
