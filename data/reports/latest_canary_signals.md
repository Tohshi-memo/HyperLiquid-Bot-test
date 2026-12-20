# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T20:52:28.669246+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0032` n `13`; crypto_alt avg `-0.3682` n `240`; crypto_major avg `-0.363` n `8`; equity avg `-0.0608` n `170`; fx avg `-0.0057` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0012` n `21`; unknown avg `1.2226` n `1287`
- 1h: commodity avg `-0.0373` n `13`; crypto_alt avg `-0.2751` n `240`; crypto_major avg `-0.2309` n `8`; equity avg `0.0068` n `170`; fx avg `-0.0065` n `6`; index avg `0.0066` n `27`; metal avg `0.0017` n `21`; unknown avg `0.8963` n `1259`
- 4h: commodity avg `-0.0475` n `13`; crypto_alt avg `-0.0783` n `240`; crypto_major avg `0.2881` n `8`; equity avg `0.1772` n `170`; fx avg `0.0012` n `6`; index avg `0.023` n `27`; metal avg `0.0103` n `21`; unknown avg `0.0626` n `1219`
- 24h: commodity avg `-0.0015` n `13`; crypto_alt avg `-0.8708` n `240`; crypto_major avg `-0.1785` n `8`; equity avg `-0.2641` n `170`; fx avg `-0.005` n `6`; index avg `-0.0082` n `27`; metal avg `-0.0021` n `21`; unknown avg `-0.3129` n `1010`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0694`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0584`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0555`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0546`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0521`, n `668`, weak_sample_signal
