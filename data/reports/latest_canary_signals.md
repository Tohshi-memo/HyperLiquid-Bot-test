# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T14:37:32.722002+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.5049` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.2002` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1171` n `13`; crypto_alt avg `-0.7074` n `240`; crypto_major avg `-0.9453` n `8`; equity avg `-1.0299` n `169`; fx avg `-0.0009` n `6`; index avg `-0.0216` n `27`; metal avg `-0.149` n `21`; unknown avg `-0.1732` n `1275`
- 1h: commodity avg `-0.2453` n `13`; crypto_alt avg `-0.9209` n `240`; crypto_major avg `-1.2278` n `8`; equity avg `-1.0762` n `169`; fx avg `-0.0147` n `6`; index avg `-0.0276` n `27`; metal avg `-0.2216` n `21`; unknown avg `12.2329` n `1259`
- 4h: commodity avg `-0.2878` n `13`; crypto_alt avg `-0.5502` n `240`; crypto_major avg `-1.5124` n `8`; equity avg `-0.7925` n `169`; fx avg `-0.0635` n `6`; index avg `-0.0075` n `27`; metal avg `-0.1945` n `21`; unknown avg `12.036` n `1243`
- 24h: commodity avg `-1.411` n `13`; crypto_alt avg `-2.414` n `240`; crypto_major avg `-4.3305` n `8`; equity avg `-4.3097` n `169`; fx avg `-0.0676` n `6`; index avg `-0.5622` n `27`; metal avg `-0.7647` n `21`; unknown avg `11.2275` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1405`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
