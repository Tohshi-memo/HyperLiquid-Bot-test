# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T00:37:31.951281+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.6119` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.005` n `13`; crypto_alt avg `0.1868` n `240`; crypto_major avg `-0.0062` n `8`; equity avg `-0.0039` n `168`; fx avg `-0.0178` n `6`; index avg `0.0027` n `27`; metal avg `-0.0274` n `21`; unknown avg `3.9198` n `1265`
- 1h: commodity avg `-0.0224` n `13`; crypto_alt avg `0.2304` n `240`; crypto_major avg `0.2421` n `8`; equity avg `0.3351` n `168`; fx avg `-0.0451` n `6`; index avg `0.05` n `27`; metal avg `-0.0794` n `21`; unknown avg `170.6173` n `1239`
- 4h: commodity avg `0.0507` n `13`; crypto_alt avg `-1.1658` n `240`; crypto_major avg `-1.682` n `8`; equity avg `-0.8976` n `168`; fx avg `-0.0633` n `6`; index avg `-0.0701` n `27`; metal avg `-0.2603` n `21`; unknown avg `2.6111` n `1099`
- 24h: commodity avg `0.1639` n `13`; crypto_alt avg `-0.35` n `240`; crypto_major avg `-1.4952` n `8`; equity avg `-0.2914` n `168`; fx avg `-0.0997` n `6`; index avg `-0.1152` n `27`; metal avg `0.7629` n `21`; unknown avg `228.9489` n `984`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0511`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0474`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.045`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0431`, n `668`, weak_sample_signal
