# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T18:37:31.902948+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.43` - Polymarket crypto volume is unusually high.
- 1h_index_leads_crypto: score `1.4112` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0143` n `13`; crypto_alt avg `-1.1385` n `240`; crypto_major avg `-1.5331` n `8`; equity avg `-0.2883` n `169`; fx avg `0.0008` n `6`; index avg `-0.0253` n `27`; metal avg `-0.0224` n `21`; unknown avg `-0.1126` n `1271`
- 1h: commodity avg `-0.013` n `13`; crypto_alt avg `-1.4475` n `240`; crypto_major avg `-1.414` n `8`; equity avg `-0.0868` n `169`; fx avg `0.0` n `6`; index avg `-0.0028` n `27`; metal avg `-0.0337` n `21`; unknown avg `42.98` n `1211`
- 4h: commodity avg `-0.005` n `13`; crypto_alt avg `0.1266` n `240`; crypto_major avg `0.0821` n `8`; equity avg `0.1706` n `169`; fx avg `0.0295` n `6`; index avg `0.0244` n `27`; metal avg `-0.0085` n `21`; unknown avg `42.056` n `1189`
- 24h: commodity avg `-0.2102` n `13`; crypto_alt avg `-10.1941` n `240`; crypto_major avg `-10.6499` n `8`; equity avg `-1.4683` n `169`; fx avg `-0.0053` n `6`; index avg `-0.1058` n `27`; metal avg `-0.045` n `21`; unknown avg `48.331` n `1025`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1043`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0986`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0582`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.057`, n `668`, weak_sample_signal
