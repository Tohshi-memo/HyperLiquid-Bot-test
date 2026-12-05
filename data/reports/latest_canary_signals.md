# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T23:37:24.104026+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.0006` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0062` n `13`; crypto_alt avg `0.0217` n `240`; crypto_major avg `0.0262` n `8`; equity avg `0.0008` n `169`; fx avg `-0.0039` n `6`; index avg `0.0253` n `27`; metal avg `-0.0023` n `21`; unknown avg `0.1495` n `1271`
- 1h: commodity avg `-0.0054` n `13`; crypto_alt avg `-0.7413` n `240`; crypto_major avg `-1.0655` n `8`; equity avg `-0.3732` n `169`; fx avg `-0.0013` n `6`; index avg `-0.0649` n `27`; metal avg `-0.0436` n `21`; unknown avg `-0.2884` n `1243`
- 4h: commodity avg `0.0171` n `13`; crypto_alt avg `0.9692` n `240`; crypto_major avg `0.0891` n `8`; equity avg `-0.081` n `169`; fx avg `0.0461` n `6`; index avg `-0.046` n `27`; metal avg `-0.0185` n `21`; unknown avg `2.2527` n `1181`
- 24h: commodity avg `-0.0262` n `13`; crypto_alt avg `0.5692` n `240`; crypto_major avg `-2.7606` n `8`; equity avg `0.3251` n `169`; fx avg `0.089` n `6`; index avg `-0.0103` n `27`; metal avg `0.0413` n `21`; unknown avg `271.2093` n `1050`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0724`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
