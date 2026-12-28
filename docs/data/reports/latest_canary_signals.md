# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T11:52:29.964620+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.47` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0116` n `13`; crypto_alt avg `-0.0638` n `240`; crypto_major avg `-0.2279` n `8`; equity avg `-0.1387` n `206`; fx avg `-0.0034` n `6`; index avg `-0.0056` n `27`; metal avg `-0.0003` n `21`; unknown avg `0.3905` n `1374`
- 1h: commodity avg `0.0707` n `13`; crypto_alt avg `0.1101` n `240`; crypto_major avg `0.0495` n `8`; equity avg `0.0185` n `206`; fx avg `-0.0145` n `6`; index avg `0.008` n `27`; metal avg `-0.0137` n `21`; unknown avg `392.0217` n `1290`
- 4h: commodity avg `-0.0332` n `13`; crypto_alt avg `0.5021` n `240`; crypto_major avg `0.3862` n `8`; equity avg `0.4619` n `206`; fx avg `0.0008` n `6`; index avg `0.0496` n `27`; metal avg `0.1036` n `21`; unknown avg `445.5536` n `1146`
- 24h: commodity avg `-0.2914` n `13`; crypto_alt avg `-3.5641` n `240`; crypto_major avg `-3.106` n `8`; equity avg `-2.1487` n `206`; fx avg `0.092` n `6`; index avg `-0.1592` n `27`; metal avg `-0.4104` n `21`; unknown avg `511.0817` n `997`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1248`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
