# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T16:37:40.097025+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.05` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0293` n `13`; crypto_alt avg `0.0239` n `240`; crypto_major avg `0.1905` n `8`; equity avg `0.2489` n `196`; fx avg `0.005` n `6`; index avg `0.0115` n `27`; metal avg `0.0869` n `21`; unknown avg `0.0991` n `1366`
- 1h: commodity avg `0.1385` n `13`; crypto_alt avg `0.4448` n `240`; crypto_major avg `0.8431` n `8`; equity avg `0.6361` n `196`; fx avg `0.0161` n `6`; index avg `0.037` n `27`; metal avg `0.1681` n `21`; unknown avg `1.4254` n `1332`
- 4h: commodity avg `-0.0844` n `13`; crypto_alt avg `-0.4708` n `240`; crypto_major avg `-0.6936` n `8`; equity avg `0.5068` n `196`; fx avg `0.0024` n `6`; index avg `0.0295` n `27`; metal avg `0.039` n `21`; unknown avg `94.9337` n `1330`
- 24h: commodity avg `-0.7692` n `13`; crypto_alt avg `2.1682` n `240`; crypto_major avg `2.2918` n `8`; equity avg `1.0639` n `194`; fx avg `-0.0309` n `6`; index avg `0.1244` n `27`; metal avg `0.1335` n `21`; unknown avg `3.5909` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1548`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0571`, n `668`, weak_sample_signal
