# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T22:07:30.679607+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0088` n `13`; crypto_alt avg `0.3342` n `240`; crypto_major avg `0.3038` n `8`; equity avg `0.0221` n `168`; fx avg `-0.006` n `6`; index avg `0.001` n `27`; metal avg `0.0016` n `21`; unknown avg `10.6244` n `1247`
- 1h: commodity avg `0.0233` n `13`; crypto_alt avg `-0.0264` n `240`; crypto_major avg `-0.3606` n `8`; equity avg `-0.0593` n `168`; fx avg `-0.0091` n `6`; index avg `0.0069` n `27`; metal avg `-0.0037` n `21`; unknown avg `28.0024` n `1239`
- 4h: commodity avg `0.0972` n `13`; crypto_alt avg `-0.333` n `240`; crypto_major avg `-0.3581` n `8`; equity avg `-0.3342` n `168`; fx avg `-0.0151` n `6`; index avg `-0.0481` n `27`; metal avg `-0.028` n `21`; unknown avg `197.13` n `1157`
- 24h: commodity avg `0.1881` n `13`; crypto_alt avg `-0.5966` n `240`; crypto_major avg `-1.3485` n `8`; equity avg `-0.0124` n `168`; fx avg `-0.088` n `6`; index avg `-0.0307` n `27`; metal avg `0.7838` n `21`; unknown avg `162.3011` n `1062`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0571`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0552`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0515`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.05`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0462`, n `668`, weak_sample_signal
