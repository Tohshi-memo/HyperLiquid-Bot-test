# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T00:52:37.624195+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.5165` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0186` n `13`; crypto_alt avg `0.1765` n `240`; crypto_major avg `0.074` n `8`; equity avg `0.0728` n `168`; fx avg `0.0125` n `6`; index avg `0.0128` n `27`; metal avg `0.0188` n `21`; unknown avg `2.0591` n `1267`
- 1h: commodity avg `0.0174` n `13`; crypto_alt avg `0.3749` n `240`; crypto_major avg `0.2541` n `8`; equity avg `0.4327` n `168`; fx avg `-0.037` n `6`; index avg `0.068` n `27`; metal avg `0.0048` n `21`; unknown avg `330.7441` n `1243`
- 4h: commodity avg `0.0311` n `13`; crypto_alt avg `-1.0258` n `240`; crypto_major avg `-1.5795` n `8`; equity avg `-0.9271` n `168`; fx avg `-0.0536` n `6`; index avg `-0.063` n `27`; metal avg `-0.2447` n `21`; unknown avg `2.7999` n `1099`
- 24h: commodity avg `0.1817` n `13`; crypto_alt avg `-0.2859` n `240`; crypto_major avg `-1.3705` n `8`; equity avg `-0.3077` n `168`; fx avg `-0.0902` n `6`; index avg `-0.1218` n `27`; metal avg `0.8106` n `21`; unknown avg `231.364` n `984`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.051`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0477`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0431`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0423`, n `668`, weak_sample_signal
