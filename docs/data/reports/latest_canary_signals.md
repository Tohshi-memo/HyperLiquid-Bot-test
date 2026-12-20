# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T07:52:27.637031+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0086` n `13`; crypto_alt avg `0.1268` n `240`; crypto_major avg `0.2532` n `8`; equity avg `0.0327` n `170`; fx avg `0.0052` n `6`; index avg `-0.0005` n `27`; metal avg `0.0081` n `21`; unknown avg `2.1582` n `1290`
- 1h: commodity avg `0.0189` n `13`; crypto_alt avg `0.146` n `240`; crypto_major avg `0.1104` n `8`; equity avg `-0.0034` n `170`; fx avg `0.0068` n `6`; index avg `0.004` n `27`; metal avg `0.0056` n `21`; unknown avg `-0.0285` n `1266`
- 4h: commodity avg `-0.0108` n `13`; crypto_alt avg `0.1571` n `240`; crypto_major avg `0.4001` n `8`; equity avg `0.117` n `170`; fx avg `-0.0113` n `6`; index avg `0.0104` n `27`; metal avg `0.0111` n `21`; unknown avg `0.0263` n `1228`
- 24h: commodity avg `0.0106` n `13`; crypto_alt avg `-0.8087` n `240`; crypto_major avg `-1.0096` n `8`; equity avg `-0.347` n `170`; fx avg `-0.0007` n `6`; index avg `-0.0297` n `27`; metal avg `-0.0305` n `21`; unknown avg `5.1412` n `920`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0671`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0628`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
